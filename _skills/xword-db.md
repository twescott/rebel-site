Query the crossword word database at `~/Projects/xword-db/words.db` (the xword-db repo).

`words.db` is not tracked in git; the repo stores it split under `db_split/`. If it is missing, rebuild it first: `cd ~/Projects/xword-db && node merge_db.js`.

## Database access

Always use `better-sqlite3` via node. Never use the sqlite3 CLI. Example pattern:

```js
const os = require('os');
const path = require('path');
const Database = require('better-sqlite3');
const db = new Database(path.join(os.homedir(), 'Projects/xword-db/words.db'), { readonly: true });
```

Run queries from `~/Projects/xword-db` (its `package.json` provides `better-sqlite3`; run `npm install` there once if `node_modules/` is missing), using the full path to the DB. Node does not expand `~`, so build the path with `os.homedir()` as above.

## Schema

```
words        (word TEXT PK, score INTEGER, length INTEGER, status TEXT, my_score INTEGER, special TEXT)
word_lists   (word TEXT, list_name TEXT, PK(word, list_name))
word_categories (word TEXT, category TEXT, PK(word, category))
affixes      (affix TEXT PK, type TEXT, real_word INTEGER, notes TEXT)
```

Tags are stored in `word_categories` as a many-to-many relationship — a word can have any number of tags.

## Tag breakdowns

When the user asks for a "tag breakdown" or "breakdown of tags", always show the **combination view**: group by word, concatenate all tags per word, then count how many words share each exact combination. Never show flat per-tag counts as the primary result.

```js
const rows = db.prepare(`
  SELECT combo, COUNT(*) AS n FROM (
    SELECT word, GROUP_CONCAT(category ORDER BY category) AS combo
    FROM word_categories
    GROUP BY word
  )
  GROUP BY combo
  ORDER BY n DESC
`).all();

rows.forEach(r => console.log(r.n.toLocaleString().padStart(8), ' ', r.combo));
```

## User request

$ARGUMENTS
