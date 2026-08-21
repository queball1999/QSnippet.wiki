# Database Schema

QSnippet stores all application data in a single SQLite file managed by `utils/snippet_db.py`.
This page documents every table, index, virtual table, and trigger in the database, plus the
concurrency model and input validation layer.

## Contents

1. [File Location](#file-location)
2. [Connection Configuration](#connection-configuration)
3. [Tables](#tables)
   - [snippets](#snippets)
   - [custom_placeholders](#custom_placeholders)
   - [vault_folders](#vault_folders)
4. [Indexes](#indexes)
5. [Full-Text Search](#full-text-search)
   - [snippets_fts virtual table](#snippets_fts-virtual-table)
   - [Sync Triggers](#sync-triggers)
   - [Search Query Behaviour](#search-query-behaviour)
6. [Input Validation](#input-validation)
7. [Schema Migrations](#schema-migrations)
8. [Concurrency Model](#concurrency-model)

---

## File Location

The database file is named `snippets.db`. Its location depends on the **Database Path** setting:

| Scenario | Path |
|---|---|
| Default (no custom path set) | OS app-data directory (`%APPDATA%\QSnippet\` on Windows) |
| Custom path configured | User-specified directory (supports cloud-synced folders and network shares) |

The path is resolved at startup in `utils/file_utils.py` and passed into `SnippetDB.__init__`.

---

## Connection Configuration

The following SQLite pragmas are applied on every connection:

| Pragma | Value | Reason |
|---|---|---|
| `journal_mode` | `WAL` | Write-Ahead Logging allows concurrent reads alongside a write; critical for the keyboard expander thread reading while the UI writes. |
| `busy_timeout` | `30000` ms | Prevents `SQLITE_BUSY` errors under contention by waiting up to 30 s before failing. |
| `synchronous` | `NORMAL` | Durability suitable for local app data; faster than `FULL` without meaningful data-loss risk on modern hardware. |
| `foreign_keys` | `ON` | Enforces referential integrity (relevant if FK constraints are added in future migrations). |

A single shared `sqlite3.Connection` is held for the lifetime of the process. A reentrant
`threading.RLock` serialises all access. See [Concurrency Model](#concurrency-model) for details.

---

## Tables

### snippets

The primary table. Every snippet the user creates is a row here.

```sql
CREATE TABLE IF NOT EXISTS snippets (
    id           INTEGER PRIMARY KEY AUTOINCREMENT,
    enabled      BOOLEAN DEFAULT True,
    label        TEXT NOT NULL,
    trigger      TEXT UNIQUE NOT NULL,
    snippet      TEXT NOT NULL,
    paste_style  TEXT,
    return_press BOOLEAN DEFAULT False,
    folder       TEXT,
    tags         TEXT DEFAULT '',
    is_encrypted BOOLEAN DEFAULT 0   -- added via migration; see Schema Migrations
)
```

| Column | Type | Notes |
|---|---|---|
| `id` | `INTEGER` | Auto-incrementing primary key. Also the `rowid` used by the FTS index. |
| `enabled` | `BOOLEAN` | `1` = snippet is active and will expand; `0` = disabled (not included in the trigger index). |
| `label` | `TEXT` | Human-readable name shown in the UI. Max 500 characters. |
| `trigger` | `TEXT UNIQUE` | The typed shortcut that triggers expansion (e.g. `/hello`). Unique constraint creates an implicit index - no separate B-tree index is maintained. Max 255 characters. |
| `snippet` | `TEXT` | The expansion content. Stores plaintext normally; stores an AES-256-GCM ciphertext blob for vault snippets. Max 1 MB. |
| `paste_style` | `TEXT` | How the snippet is pasted: `"clipboard"`, `"keystroke"`, etc. |
| `return_press` | `BOOLEAN` | Whether a Return/Enter keypress is simulated after expansion. |
| `folder` | `TEXT` | Slash-separated folder path (e.g. `"Work/Drafts"`). `NULL` or empty = no folder. |
| `tags` | `TEXT` | Comma-separated tag list (e.g. `"greet,email"`). Max 1000 characters. |
| `is_encrypted` | `BOOLEAN` | `1` if the `snippet` column holds encrypted ciphertext (vault snippet). Added in v0.0.7 via `ALTER TABLE`. |

---

### custom_placeholders

Stores user-defined placeholder values (e.g. `{{name}}`, `{{email}}`) that are substituted into
snippets at expansion time. Individual placeholders can be vault-encrypted for sensitive values.

```sql
CREATE TABLE IF NOT EXISTS custom_placeholders (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    name        TEXT UNIQUE NOT NULL,
    value       TEXT NOT NULL DEFAULT '',
    description TEXT NOT NULL DEFAULT '',
    is_encrypted BOOLEAN NOT NULL DEFAULT 0   -- added via migration; see Schema Migrations
)
```

| Column | Type | Notes |
|---|---|---|
| `id` | `INTEGER` | Auto-incrementing primary key. |
| `name` | `TEXT UNIQUE` | Placeholder key used in snippet templates (e.g. `name` → `{{name}}`). |
| `value` | `TEXT` | Current substitution value (user-editable). Stores plaintext normally; stores AES-256-GCM ciphertext for encrypted placeholders. |
| `description` | `TEXT` | Helper text shown in the Settings UI. |
| `is_encrypted` | `BOOLEAN` | `1` if the `value` holds encrypted ciphertext (vault placeholder). `0` for plaintext. Added in v0.0.7 via migration. |

Four built-in placeholders (`name`, `location`, `email`, `phone`) are seeded on first run via
`INSERT OR IGNORE`, so user-modified values are never overwritten on upgrade. All seeded
placeholders have `is_encrypted = 0`.

See [[Vault#Vault Placeholders]] for details on encrypted placeholders.

---

### vault_folders

Records which folder paths are designated as vault (encrypted) folders.

```sql
CREATE TABLE IF NOT EXISTS vault_folders (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    folder_path TEXT UNIQUE NOT NULL
)
```

| Column | Type | Notes |
|---|---|---|
| `id` | `INTEGER` | Auto-incrementing primary key. |
| `folder_path` | `TEXT UNIQUE` | Exact folder path string (e.g. `"Vault"` or `"Work/Secrets"`). Only root vault paths are stored; `is_under_vault_folder()` walks the path hierarchy at runtime to handle nested sub-folders. |

When a snippet's folder matches or is nested inside a vault folder path, its `snippet` content is
automatically encrypted on write and decrypted on read. See [Vault](Vault.md) for the full
encryption design.

---

## Indexes

Indexes are created (idempotently) in `SnippetDB.create_indexes()` on every startup.

| Index name | Column(s) | Purpose |
|---|---|---|
| `idx_snippets_enabled` | `enabled` | Speeds up `get_enabled_trigger_index()` (`WHERE enabled = 1`) which runs every time the keyboard expander refreshes its trigger map. |
| `idx_snippets_folder_id` | `(folder, id)` | Composite index covering `ORDER BY folder, id` in `get_all_snippets()` and folder-filtered queries. More efficient than a single-column folder index for sorted loads. |
| `idx_snippets_label` | `label` | Supports label-based filtering and future sorted list queries. |
| `idx_snippets_tags` | `tags` | Used by `get_all_tags()` and `delete_tag()` which filter by `tags LIKE ?`. |
| `idx_snippets_encrypted` | `is_encrypted` | Used by `get_vault_snippets()` (`WHERE is_encrypted = 1`) to avoid a full table scan when loading vault content. |
| *(implicit)* | `trigger` | The `UNIQUE` constraint on `trigger` creates an implicit B-tree index automatically. A separate `idx_snippets_trigger` is intentionally omitted to avoid maintaining a redundant structure. |

`SELECT COUNT(*) FROM snippets` (used in `seed_empty_db` and `get_snippet_count`) does not
benefit from B-tree indexes - SQLite counts rows via its internal page metadata and the query is
already O(1) for practical snippet counts.

---

## Full-Text Search

### snippets_fts virtual table

```sql
CREATE VIRTUAL TABLE snippets_fts USING fts5(
    label, trigger, snippet, tags,
    content='snippets', content_rowid='id',
    tokenize='trigram'
)
```

`snippets_fts` is an FTS5 **content table** - the actual text lives in `snippets`; FTS5 only
maintains the inverted index. The `trigram` tokenizer breaks every piece of text into overlapping
3-character sequences at index time, enabling **infix (substring) matching** - equivalent to
`LIKE '%keyword%'` but served from the index rather than a full table scan.

This means searching for `"hello"` finds rows containing "hello" anywhere in the indexed columns
(e.g. `say-hello`, `Hello World`, `helloworld`) without reading every row.

**Availability:** `tokenize='trigram'` requires SQLite 3.35.0 or later (released March 2021).
`setup_fts()` catches `OperationalError` on older builds and sets `self.fts_available = False`,
causing `search_snippets()` to fall back to LIKE automatically. No manual configuration is needed.

**Vault caveat:** The `snippet` column is indexed as-is. For vault snippets, this column holds
encrypted ciphertext, so searching inside the snippet body will not return meaningful results for
those rows. Labels, triggers, and tags are never encrypted and remain fully searchable.

### Sync Triggers

Four triggers keep the FTS index in sync with `snippets` automatically:

| Trigger | Fires | Action |
|---|---|---|
| `snippets_ai` | `AFTER INSERT ON snippets` | Inserts the new row into `snippets_fts`. |
| `snippets_bd` | `BEFORE DELETE ON snippets` | Removes the row from `snippets_fts` before it is deleted. |
| `snippets_bu` | `BEFORE UPDATE ON snippets` | Removes the old version of the row from `snippets_fts`. |
| `snippets_au` | `AFTER UPDATE ON snippets` | Inserts the updated row into `snippets_fts`. |

Update is handled as a delete-then-insert pair (before + after) because FTS5 content tables cannot
update in place.

`setup_fts()` runs on every startup and exits immediately if the trigram table and all four
triggers already exist. If the table is missing or was created without the trigram tokenizer (e.g.
a database from an older version), it drops and recreates the table, reinstalls the triggers, and
runs `INSERT INTO snippets_fts(snippets_fts) VALUES('rebuild')` to repopulate from existing rows.

### Search Query Behaviour

When FTS is available, `search_snippets(keyword)` issues:

```sql
SELECT s.* FROM snippets s
WHERE s.id IN (
    SELECT rowid FROM snippets_fts WHERE snippets_fts MATCH '"keyword"'
)
ORDER BY s.folder, s.id
```

The keyword is wrapped in double-quotes to produce a phrase/substring match (equivalent to
`%keyword%`). Any literal double-quote characters in user input are doubled (`""`) to prevent
injection into the FTS query syntax.

When FTS is unavailable, the query falls back to:

```sql
SELECT * FROM snippets
WHERE label   LIKE '%keyword%' ESCAPE '\'
   OR snippet LIKE '%keyword%' ESCAPE '\'
   OR trigger LIKE '%keyword%' ESCAPE '\'
   OR tags    LIKE '%keyword%' ESCAPE '\'
```

---

## Input Validation

All snippet data passes through `validate_snippet_entry()` before any database write. Two checks
are enforced:

**Control character rejection** - any field containing characters in the ranges `0x00-0x08`,
`0x0B-0x0C`, or `0x0E-0x1F` (non-printable ASCII) raises `DatabaseValidationError`. Tab (`0x09`)
and newline (`0x0A`) are permitted as they are valid in snippet content.

**Field length limits:**

| Field | Max length |
|---|---|
| `trigger` | 255 characters |
| `label` | 500 characters |
| `folder` | 500 characters |
| `tags` | 1,000 characters |
| `snippet` | 1,000,000 characters (1 MB) |

Exceeding a limit raises `DatabaseValidationError` before the write reaches SQLite.

LIKE wildcard characters (`%`, `_`, `\`) in user-supplied filter values are escaped via
`escape_like_value()` before being passed into any `LIKE` query.

---

## Schema Migrations

QSnippet handles schema evolution through targeted `ALTER TABLE` statements rather than versioned
migration files. Each migration is guarded by a `PRAGMA table_info` check so it is safe to run on
every startup against any database version.

| Migration | Added in | What it does |
|---|---|---|
| `migrate_vault_schema()` | v0.0.7 | Adds `is_encrypted BOOLEAN DEFAULT 0` to `snippets` if the column is absent. |
| `migrate_custom_placeholders_vault_schema()` | v0.0.7 | Adds `is_encrypted BOOLEAN DEFAULT 0` to `custom_placeholders` if the column is absent. |
| `migrate_placeholder_braces()` | v0.0.7 | Rewrites single-brace `{name}` tokens to `{{name}}` in every non-encrypted snippet body, for known system and custom placeholder names only. Idempotent; vault-encrypted bodies are handled separately by `VaultManager.migrate_existing_vault_snippets_braces()` on the next vault unlock, since they are ciphertext at rest and cannot be rewritten here. |

If any migration fails (e.g. on a locked read-only file), the error is logged as a
warning rather than raised - the application continues to run without the affected feature.

---

## Concurrency Model

A single `sqlite3.Connection` is shared across the main UI thread and the keyboard expander
background thread. All access is serialised through a `threading.RLock` (`self.lock`) inside
`managed_connection()`:

```
managed_connection(write=False)  →  yields conn (reads, no transaction)
managed_connection(write=True)   →  yields conn inside `with self.conn:` (auto-commit transaction)
```

WAL mode means readers never block writers and writers never block readers at the SQLite page
level - the lock primarily prevents Python-level interleaving of cursor operations on the shared
connection object.

The `busy_timeout` pragma (30 s) provides a secondary safety net: if two write transactions
somehow collide, SQLite retries internally rather than immediately raising `SQLITE_BUSY`.
