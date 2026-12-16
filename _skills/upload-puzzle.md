# Upload Puzzle to rebel-the-dog.com

Publishes a puzzle HTML file to the rebel-site GitHub repo and records its words, clues, and metadata in growlerz.db (the puzzle database in the xword-db repo).

## Paths
- **xword-db repo (scripts and DBs):** `~/Projects/xword-db`. Run node from there; it provides `better-sqlite3` (`npm install` once if `node_modules/` is missing).
- **Puzzle DB:** `~/Projects/xword-db/growlerz.db` (formerly `puzzle_clues.db`, which no longer exists)
- **rebel-site local clone:** `~/Projects/rebel-site`
- **GitHub repo:** `twescott/rebel-site` (public)
- **GitHub token:** never stored in a file. Get it from the gh CLI login via `~/Projects/xword-db/github-token.js` (`gh auth token --user twescott`; `GITHUB_TOKEN` env var overrides).
- **Puzzles directory in repo:** `puzzles/`

Node does not expand `~`; in scripts build paths with `path.join(os.homedir(), 'Projects/...')`.

## Schema reference

Matches the live `growlerz.db` schema (checked 2026-12-15). Columns this skill does not write are listed so nothing surprises you; they are filled by later tagging passes.

```sql
-- One row per (word, clue) pair.
-- A word can have MULTIPLE rows — one per distinct clue, each with its own difficulty.
-- difficulty is REQUIRED whenever clue is non-empty. NULL only when clue=''.
--   Values: 'easy' | 'medium' | 'hard'. The DB has NO CHECK constraint on difficulty — this skill enforces it.
-- source: always 'growlerz' for puzzles published here.
-- wordplay_type: every crossword clue needs one (CHECK below); set by the clue-tagging pass if not known at upload.
-- Examples for the word DREAM:
--   ('DREAM', 'What you do at night',             'easy')
--   ('DREAM', 'Martin Luther King speech subject', 'hard')
--   ('DREAM', '',                                  NULL )  ← find-it: no clue, no difficulty
clues (id INTEGER PK AUTOINCREMENT, word TEXT NOT NULL, clue TEXT NOT NULL DEFAULT '',
       wordplay_type TEXT nullable CHECK IN ('Straight','Wordplay','Hybrid','Fill-in-the-blank','Expression'),
       notes, source TEXT, dow TEXT, created_at,
       canonical_word, xref_context, domain, age_tier, difficulty TEXT nullable)
UNIQUE(word, clue)

-- One row per puzzle.
-- published_at=NULL means draft. When publishing, set it to 7 PM Pacific on the Wednesday trivia night
--   (stored as 02:00 UTC Thursday; all puzzles in the same week share the value),
--   e.g. week played 4/1/2026 → new Date('2026-04-02T02:00:00Z').getTime()/1000
-- week: integer week number; all puzzles in the same week share it.
-- url: https://rebel-the-dog.com/puzzles/YYYY-MM-DD/<type>-MMDDYYYY.html for web puzzles; NULL for printables.
puzzles (id INTEGER PK AUTOINCREMENT, name TEXT NOT NULL UNIQUE, type TEXT NOT NULL, theme TEXT,
         published_at INTEGER nullable, created_at INTEGER NOT NULL DEFAULT now,
         week INTEGER nullable, url TEXT nullable, diversity_vetted_at INTEGER nullable,
         feedback_liked INTEGER nullable, feedback_disliked INTEGER nullable, diversity_locked_at INTEGER nullable)

-- Links a clue to a puzzle. is_theme=1 if the word/clue is part of the theme.
-- A word with multiple clues can have multiple puzzle_entries rows in the same puzzle.
-- number/dir: crossword grid position (dir 'A' = across, 'D' = down); NULL for other types.
-- is_decoy: 1 for decoy rows in printables (quote-contrary, matchmaking, ...); 0 otherwise.
puzzle_entries (id INTEGER PK AUTOINCREMENT, puzzle_id NOT NULL → puzzles.id, clue_id NOT NULL → clues.id,
                is_theme INTEGER NOT NULL DEFAULT 0, number INTEGER nullable, dir TEXT nullable,
                is_decoy INTEGER NOT NULL DEFAULT 0)
UNIQUE(puzzle_id, clue_id)

-- Free-form puzzle tags: the trivia-night date ('4/8/2026'), 'calendar:exact', 'calendar:approximate', ...
puzzle_tags (id INTEGER PK AUTOINCREMENT, puzzle_id NOT NULL → puzzles.id, tag TEXT NOT NULL)
UNIQUE(puzzle_id, tag)

-- Also in growlerz.db, not written by this skill:
--   clue_tags (clue_id → clues.id, tag; UNIQUE(clue_id, tag))
--   clue_subjects (clue_id → clues.id, subject_entity_id → subjects.db entities, is_primary, share)
--   clue_secondary_domains (clue_id → clues.id, domain)
```

Insert order matters because foreign keys are on: `puzzles` first, then `clues`, then `puzzle_entries`, then `puzzle_tags`.

**Cross-reference with words.db:** join on `clues.word = words.word` (both plain TEXT).

## Clue + difficulty rules

- **Every clue with text MUST have a difficulty** (`easy`, `medium`, or `hard`). Always ask the user.
- **No clue = no difficulty.** For puzzle types with no explicit clue (e.g. `find-it`), use `clue=''` and `difficulty=NULL`.
- **Same word, multiple clues = multiple rows.** DREAM can have an easy clue AND a hard clue — they are separate `clues` rows, each linked independently via `puzzle_entries`.
- **Same clue text, different word = separate rows** (UNIQUE is on `(word, clue)` together).

## Puzzle types
- `find-it` — Wordle-style single-answer word puzzle (clue='', difficulty=NULL, theme=answer word)
- `crossword` — Standard crossword (one or more clues per word, each with difficulty; theme words flagged with is_theme=1)
- Add new types as needed; no schema change required

## Steps to upload a puzzle

### 1. Gather metadata from the user
Always ask the user to supply — never invent:
- Puzzle name (e.g. "Find It! 4/1/2026" for a Find It, the crossword's title for a crossword)
- Puzzle type
- Theme (what is the puzzle about?)
- Trivia-night date and week number
- For each word: ALL clue texts with their difficulty (easy/medium/hard), and whether the word is a theme word
- Whether to publish now or keep as draft

### 2. Upload HTML to GitHub

```js
const fs    = require('fs');
const os    = require('os');
const path  = require('path');
const XWORD = path.join(os.homedir(), 'Projects/xword-db');
const token = require(path.join(XWORD, 'github-token.js'))();
const content = fs.readFileSync('<path-to-html-file>').toString('base64');

// Check if file already exists (need its SHA to update):
// GET https://api.github.com/repos/twescott/rebel-site/contents/puzzles/<filename>
// If 200: include "sha" field in body. If 404: omit sha.

const body = JSON.stringify({
  message: 'Add <puzzle name>',
  content,
  // sha: '<existing-sha>'  // only when updating an existing file
});
// PUT https://api.github.com/repos/twescott/rebel-site/contents/puzzles/<filename>
// Header: Authorization: token <token>
```

### 3. Record in growlerz.db

```js
const os = require('os');
const path = require('path');
const Database = require('better-sqlite3');
const db = new Database(path.join(os.homedir(), 'Projects/xword-db/growlerz.db'));
db.pragma('foreign_keys = ON');

// An existing (word, clue) row is reused as-is (INSERT OR IGNORE); its difficulty is not overwritten.
const insClue   = db.prepare("INSERT OR IGNORE INTO clues (word, clue, difficulty, source) VALUES (?,?,?,'growlerz')");
const getClue   = db.prepare('SELECT id FROM clues WHERE word=? AND clue=?');
const insPuzzle = db.prepare('INSERT OR IGNORE INTO puzzles (name, type, theme, published_at, week, url) VALUES (?,?,?,?,?,?)');
const getPuzzle = db.prepare('SELECT id FROM puzzles WHERE name=?');
const insEntry  = db.prepare('INSERT OR IGNORE INTO puzzle_entries (puzzle_id, clue_id, is_theme, number, dir, is_decoy) VALUES (?,?,?,?,?,?)');
const insTag    = db.prepare('INSERT OR IGNORE INTO puzzle_tags (puzzle_id, tag) VALUES (?,?)');

db.transaction(() => {
  // Insert puzzle record first (puzzle_entries and puzzle_tags reference it)
  // url: https://rebel-the-dog.com/puzzles/YYYY-MM-DD/<type>-MMDDYYYY.html for web puzzles; null for printables
  insPuzzle.run(puzzleName, puzzleType, theme, publishedAt ?? null, week ?? null, url ?? null);
  const puzzleId = getPuzzle.get(puzzleName).id;

  // number/dir: crossword grid position (dir 'A' or 'D'); omit for other types
  for (const { word, clue, difficulty, isTheme, number, dir, isDecoy } of entries) {
    insClue.run(word.toUpperCase(), clue ?? '', difficulty ?? null);
    const clueId = getClue.get(word.toUpperCase(), clue ?? '').id;
    insEntry.run(puzzleId, clueId, isTheme ? 1 : 0, number ?? null, dir ?? null, isDecoy ? 1 : 0);
  }

  // Tag with the trivia-night date, e.g. '4/8/2026' (plus 'calendar:exact' / 'calendar:approximate' if the theme fits the date)
  insTag.run(puzzleId, triviaNightDate);
})();

db.close();
```

### 4. (Optional) Publish — add puzzle card to puzzles.html

Fetch current `puzzles.html` from GitHub, insert a card into the puzzle grid, and PUT it back.
Only do this when the user explicitly asks to publish (move out of draft).
Also set `published_at` in the puzzles table at this time, to 7 PM Pacific on the trivia night (02:00 UTC the next day), not the current time:
```js
// e.g. trivia night Wednesday 4/1/2026 → '2026-04-02T02:00:00Z'
const publishedAt = Math.floor(new Date('<YYYY-MM-DD of the Thursday>T02:00:00Z').getTime() / 1000);
db.prepare('UPDATE puzzles SET published_at=? WHERE name=?').run(publishedAt, puzzleName);
```

## License
All puzzles published on rebel-the-dog.com are licensed under **CC BY-SA 4.0**.
Include this in every puzzle page footer:
```html
<p>This puzzle is licensed under <a href="https://creativecommons.org/licenses/by-sa/4.0/" target="_blank">CC BY-SA 4.0</a>.</p>
```

## Crossword source files
Puzzles are authored in CrosswordCompiler (.ccw files on OneDrive).
- The internal puzzle title (inside the .ccw) is the canonical title — never assume the filename matches.
- **Export as `.ipuz`** (not .puz). iPuz preserves cell shading; .puz does not. Remind the user if they offer a .puz or other format.
- Use the existing `parse-ipuz.js` parser at `~/Projects/xword-db/parse-ipuz.js`.
- Generate the HTML with `generate-crossword.js` at `~/Projects/xword-db/generate-crossword.js`.
  - Pipe (run in `~/Projects/xword-db`): `node parse-ipuz.js <path>.ipuz > puz-output.json && node generate-crossword.js`
  - Check where the generator writes its output before relying on it: as of the Ubuntu move it still had a hardcoded Windows output path (being fixed in xword-db). The page belongs in `~/Projects/rebel-site/puzzles/<filename>.html`.

## Crossword page design
These are the locked-in formatting decisions for all crossword puzzle pages:
- **Header:** puzzle title + "By [author]" only — no puzzle number, no theme
- **Page title tag:** `<title>[Puzzle Title] — Rebel the Dog</title>`
- **Black cells:** `#000000` (pure black, not navy)
- **Shaded cells:** `#d4d4d4` (gray, for theme highlights from iPuz `color:C0C0C0` cells)
- **Clues:** no word-length suffixes (strip trailing `(N)` from clue text)
- **Cell size:** `clamp(20px, 5.5vw, 40px)` on all screens
- **Layout:** grid left (~60%) + scrollable clue panels right (~40%) on desktop; stacked on mobile
- **Nav:** same as all site pages — "About" hidden on mobile (it's in the footer)

## Notes
- NEVER invent puzzle names, clue text, themes, or difficulty ratings — always ask the user.
- `growlerz.db` is tracked in the `xword-db` GitHub repo. Commit and push it after updates.
