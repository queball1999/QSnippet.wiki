# Vault

The QSnippet **Vault** is an opt-in, folder-scoped encryption feature that protects sensitive
snippets using AES-256-GCM. Vault folders look and behave like ordinary folders - snippets can be
searched, pasted, and edited normally - but their contents are stored as encrypted blobs in the
database and are never written to disk in plaintext.

## Contents

1. [Feature Summary](#feature-summary)
2. [Architecture](#architecture)
   - [Crypto Stack](#crypto-stack)
   - [Key Lifecycle](#key-lifecycle)
   - [Threading Model](#threading-model)
3. [Database Schema & Migration](#database-schema--migration)
4. [Setup](#setup)
5. [Unlock & Lock](#unlock--lock)
6. [Auto-lock](#auto-lock)
7. [Moving Snippets](#moving-snippets)
8. [Import & Export](#import--export)
9. [Change Password & Recovery Code](#change-password--recovery-code)
10. [Disable Vault](#disable-vault)
11. [Settings](#settings)
12. [v0.0.6 Compatibility](#v006-compatibility)
13. [Security Design Notes](#security-design-notes)
14. [Implementation Map](#implementation-map)

## Feature Summary

| Property | Value |
| KDF | PBKDF2-HMAC-SHA256, 600,000 iterations (NIST SP 800-132 2024) |
| Salt | 16 bytes, random per-vault (stored in `config.yaml`) |
| In-memory key | `bytearray` - can be explicitly zeroed on lock |
| Nonce | 12 bytes, random per-encrypt (prepended to ciphertext) |
| Recovery code | AES-GCM key-wrapping of the vault key using a KDF-derived key from the code |
| Scope | Per folder - any folder can be individually marked as a vault folder |
| Access | Password dialog at unlock; auto-lock after configurable idle timeout |
| DB impact | One nullable `BOOLEAN` column (`is_encrypted`) added to `snippets` via migration |

## Architecture

### Crypto Stack

```
Password  ──PBKDF2-HMAC-SHA256 (600k iters, 32B salt)──► 32-byte key (bytearray)
                                                              │
                                              ┌───────────────▼───────────────┐
Snippet text  ──────────────────────────────► │  AES-256-GCM encrypt          │
                                              │  nonce (12B) || ciphertext    │
                                              └───────────────────────────────┘

Recovery code ──PBKDF2-HMAC-SHA256──► rec_key ──AES-GCM wrap──► wrapped_key
                                                                (stored in config.yaml)
```

`VaultManager.encrypt(plaintext)` → `bytes` (nonce + ciphertext + GCM tag)  
`VaultManager.decrypt(blob)` → `str` (original plaintext)

Both raise `VaultError` if the vault is locked or if GCM tag verification fails.

### Key Lifecycle

```
setup()            → derive key from password → store salt; if recovery: wrap key
unlock()           → derive key from password → verify HMAC → load key into self.key
unlock_with_recovery_code() → unwrap key using rec_key → load into self.key; zero rec_key
lock()             → zero self.key bytearray; cancel timer; emit lock_callback
change_password()  → [pause timer] → derive new key → re-encrypt all snippets
                   → update config with new salt/hmac → [reset timer on success]
disable_vault()    → [pause timer] → decrypt all snippets → mark is_encrypted=False
                   → remove vault config section → remove vault folder markers
```

The in-memory key is a `bytearray` so it can be zeroed with
`for i in range(len(self.key)): self.key[i] = 0`
on lock, preventing key material from lingering in GC-reachable memory.

`rec_key` (the intermediate key derived from the recovery code) is zeroed in `finally` blocks
after every operation that uses it (`setup`, `unlock_with_recovery_code`,
`force_change_password_authenticated`).

### Threading Model

`VaultManager` uses a `threading.Lock` (`_lock`) around all state mutations.

The auto-lock timer is a `threading.Timer` daemon thread. When it fires:

1. It calls `self.lock()` on `VaultManager`.
2. It then calls the registered `lock_callback` - **which fires in the daemon thread, not the Qt
   main thread**.

Any `lock_callback` that touches Qt objects (widgets, signals, menus) **must** marshal back to the
main thread, e.g. via `QMetaObject.invokeMethod(..., Qt.QueuedConnection)` or a queued signal.

Password-change and disable-vault operations call `_pause_timer()` before starting and
`reset_timer()` (on success) or `_resume_timer()` (on failure) after finishing, preventing the
timer from firing mid-re-encryption and corrupting the database.

## Database Schema & Migration

The vault feature adds one column to the existing `snippets` table:

```sql
ALTER TABLE snippets ADD COLUMN is_encrypted BOOLEAN DEFAULT 0;
```

And one new table for vault folder tracking:

```sql
CREATE TABLE IF NOT EXISTS vault_folders (
    folder TEXT PRIMARY KEY
);
```

Both migrations run in `SnippetDB.__init__()` before any UI appears, via:

- `migrate_vault_schema()` - idempotent `ALTER TABLE` (no-op if column already exists)
- `create_vault_folders_table()` - idempotent `CREATE TABLE IF NOT EXISTS`

This means any v0.0.6 database is automatically upgraded on first launch. **No vault folders are
created and no snippets are modified during migration** - the vault is purely opt-in.

## Setup

The vault is configured from **Settings → Vault → Set Up Vault**.

**Onboarding flow:**

```
Page 1 - Welcome        → introduces the feature; user clicks "Get Started"
Page 2 - Choose Password → user sets a strong password (PasswordField with show/hide)
Page 3 - Recovery Code   → system generates a recovery code; user copies and confirms it
         ↓ "Complete Setup" clicked on page 3
         do_setup() fires
         │
         ├── vm.setup(password, recovery_code, config)   ← crypto only, no DB writes
         │     derives key, computes HMAC, wraps key with rec_key
         ├── save_config()                               ← writes vault section to config.yaml
         └── vaultConfigured.emit()
               │
               ├── mark_folder_vault(folder)             ← DB: insert into vault_folders
               └── insert_vault_welcome_snippet()        ← DB: insert + set_snippet_encrypted(True)
```

> **DB writes only happen after `vaultConfigured` fires**, which requires the user to have
> confirmed the recovery code on page 3. No database is touched during the password-entry or
> recovery-code-display pages.

`pending_password` and `pending_recovery_code` are cleared immediately before they are consumed in
`do_setup()`, limiting the exposure window.

## Unlock & Lock

**Unlock via password:**  
Open the Vault Unlock dialog (shown automatically when a vault-folder snippet is accessed while
the vault is locked). Enter the password and click **Unlock**. On success, `VaultManager.unlock()`
derives the key and verifies it against the stored HMAC.

**Unlock via recovery code:**  
Click "Use recovery code" in the unlock dialog. Enter the code in `xxxx-xxxx-xxxx-xxxx-xxxx`
format. On success, `unlock_with_recovery_code()` unwraps the stored wrapped key and loads it into
memory.

> If you used a recovery code to unlock, you should change your vault password immediately from
> **Settings → Vault** to generate a new recovery code.

**Lock:**  
Lock manually from **Settings → Vault → Lock Vault** or wait for the auto-lock timer. Locking
zeros the in-memory key and cancels the timer.

## Auto-lock

When enabled, the vault automatically locks after a configurable period of inactivity.

| Setting | Default | Range |
| Unlock on launch | Off | On / Off |

The timer resets each time the vault is unlocked. It runs as a daemon `threading.Timer` and does
not block the UI.

Configure under **Settings → Vault**.

## Moving Snippets

Snippets can be moved between vault and non-vault folders by dragging them in the folder tree or
using the folder picker in the snippet editor.

**Moving a snippet into the vault (plaintext → vault):**  
A confirmation dialog is shown for both the drag-and-drop path and the snippet form save path:
> "This snippet is about to be moved to the vault and encrypted. Do you wish to proceed?"

If the vault is locked, a "Vault Locked" error is shown and the move is cancelled.

**Moving a snippet out of the vault (encrypted → non-vault):**  
A confirmation dialog is shown for both paths:
> "This snippet is encrypted. Moving it out of the vault will permanently decrypt its contents. Continue?"  
> *(drag-and-drop)*

> "This snippet will be permanently decrypted and moved out of the vault. Do you wish to proceed?"  
> *(form save - changing the folder field)*

If confirmed, the snippet is decrypted, stored as plaintext, and `is_encrypted` is set to `false`.
If the vault is locked at move time, a "Vault Locked" error is shown and the move is cancelled -
this prevents accidental data loss when the form shows an empty placeholder for locked snippets.

**Moving a folder into a vault folder:**  
Dragging an entire folder into a vault folder shows a confirmation before any writes occur:
> "Moving 'FolderName' into a vault folder will encrypt N snippets (including any sub-folders).
> Do you wish to proceed?"

On confirmation, the folder path is updated and **all snippets in the folder and every
sub-folder** are encrypted atomically in a single DB transaction. If the vault is locked, the
operation is blocked with a "Vault Locked" error.

**Moving a folder out of a vault folder:**  
A similar confirmation is shown:
> "Moving 'FolderName' out of the vault will permanently decrypt N snippets (including any
> sub-folders). Do you wish to proceed?"

On confirmation, all snippets in the subtree are decrypted atomically.

**Renaming a vault root folder:**  
When a vault root folder is renamed (e.g. "Vault" → "MyVault"), the `vault_folders` registry is
updated automatically so vault protection continues under the new name - no content is
re-encrypted.

**Moving a vault root folder:**  
When a vault root folder is drag-and-dropped to a new location (e.g. "Vault" → "personal/Vault"),
the `vault_folders` entry is updated to the new path. If the new location is already inside
another vault, the moved folder is implicitly protected and no new root entry is added. No
encrypt/decrypt is needed - snippets remain encrypted throughout.

Vault awareness is enforced at the **data layer** via `SnippetDB.insert_snippet_vault_aware()` for
single-snippet operations and `SnippetDB.bulk_encrypt_folder_snippets()` for whole-folder moves, so
it applies regardless of which UI path triggers the write.

## Import & Export

### Export

When exporting snippets via **File → Export**, the wizard displays a **Vault Export Options** panel
whenever the vault is configured or vault snippets are included in the selection. Three paths are
available:

#### 1. Encrypt entire export (full-file AES-256-GCM)

Available when the vault is configured. Check **"Encrypt entire export with vault password"** to
produce a self-contained encrypted YAML bundle:

```yaml
qsnippet_export:
  version: 1
  encrypted: true
  kdf_salt: <base64, 32-byte random>
  kdf_iterations: 600000
  data: <base64 of 12-byte-nonce || AES-256-GCM-ciphertext || 16-byte-tag>
```

- A fresh random salt is generated per export - the key is **independent** of the vault's in-memory
  key and can be decrypted on any machine that knows the password.
- Before saving, the wizard prompts for the vault password and verifies it against the stored
  verifier (HMAC-SHA256) before encrypting. Entering the wrong password is rejected without creating
  a file.
- The inner content is a standard `snippets:` YAML document, encrypted as a single blob.

#### 2. Keep vault snippets encrypted (per-snippet)

Available when vault snippets are in the selection. Check **"Keep vault snippets encrypted in export"**
to preserve the encrypted blobs from the database verbatim:

```yaml
snippets:
  - label: "My Secret"
    trigger: "/secret"
    snippet: "<base64_encrypted_blob>"
    is_encrypted: true
    folder: "Vault"
```

- These entries can only be decrypted on a machine where the **same vault** is unlocked.
- This option is disabled (greyed out) when full-file encryption is also selected, since the full
  bundle already protects all content.

#### 3. Plain export (default)

If neither encryption option is checked and vault snippets are selected, the wizard shows a
confirmation dialog:

> "X vault snippet(s) will be exported as plain text. The exported file will not be encrypted and
> anyone with access to it will be able to read these snippets. Are you sure?"

The export proceeds only after explicit confirmation.

**Note:** If the vault is locked when an export runs, locked vault snippets are listed in the table
as **[Vault - Locked]** and their checkboxes are disabled - they cannot be selected for export.
Unlock the vault first to include them.

### Import

The wizard detects the file format automatically:

#### Encrypted bundle (`qsnippet_export.encrypted: true`)

If the YAML file contains the encrypted export header, the wizard prompts for the vault password
before any content is shown. The inner YAML is decrypted entirely in memory; the file is never
written to disk in plaintext. If the wrong password is entered, the wizard shows an error and
allows re-entry. Cancelling the password prompt aborts the import.

#### Per-snippet encrypted entries (`is_encrypted: true`)

If individual snippets in the file have `is_encrypted: true`:

- **Vault unlocked** - blobs are decrypted in memory before the validation pass. The decrypted
  content is shown in the table and imported normally.
- **Vault locked** - blobs are replaced with an empty string, the row is shown as **[Vault Locked]**
  and disabled (unchecked, cannot be selected). A banner warns that the vault must be unlocked to
  import these snippets.
- **Decryption error** - row shown as **[Decrypt Failed]** and disabled.

#### Plain YAML

Standard import: each entry's `id` and `is_encrypted` fields are stripped before insertion.
`insert_snippet_vault_aware()` handles encryption: if the destination folder is a vault folder,
the snippet content is encrypted before it is stored in the database. If the vault is locked and
snippets are bound for a vault folder, those snippets are skipped and the import summary reports
the count of skipped entries.

## Change Password & Recovery Code

From **Settings → Vault → Change Password** (or **Use Recovery Code** to force-change after
a lockout):

1. The operation runs on a background `QThread` - the UI stays responsive.
2. The auto-lock timer is paused for the duration of the operation.
3. Every encrypted snippet is decrypted with the old key and re-encrypted with the new key.
4. A new random salt and HMAC are written to `config.yaml`.
5. If a recovery code is set, a new wrapped key is generated from the new password and new code.
6. On success, the timer is reset. On failure, the timer resumes and the old key remains active.

The re-encryption loop is atomic from the vault's perspective: if any snippet fails, the operation
rolls back (old key remains in memory) and an error is shown. The database may have been partially
updated; a subsequent retry will complete the migration.

## Disable Vault

From **Settings → Vault → Disable Vault**:

1. All encrypted snippets are decrypted and stored as plaintext.
2. `is_encrypted` is set to `false` for all affected snippets.
3. The vault folder markers are removed from `vault_folders`.
4. The `vault` section is removed from `config.yaml`.

This operation also runs on a background `QThread`. The vault cannot be re-enabled without
going through the setup wizard again.

## Vault Placeholders

In addition to vault-protected snippets, custom placeholders can also be individually encrypted
using the same AES-256-GCM system. This allows sensitive information like API keys, passwords, or
tokens to be stored as encrypted custom placeholders that can be used in **any snippet** - whether
the snippet itself is in a vault folder or not.

### Creating Encrypted Placeholders

From **Tools → Custom → Manage Placeholders...**:

1. Click **Add Placeholder**
2. Enter the placeholder name, description, and sensitive value
3. Check the **Vault Encrypted** checkbox
4. Click **Save** (requires vault to be unlocked)

Encrypted placeholders are stored as AES-256-GCM ciphertext in the database, just like encrypted
snippets.

### Using Encrypted Placeholders

Once created, encrypted placeholders work exactly like regular custom placeholders:

```
Trigger: /api_call
Text: curl https://api.example.com -H "Authorization: Bearer {{api_key}}"
```

When this snippet is expanded:
- If the vault is already unlocked, `{{api_key}}` is decrypted and replaced immediately
- If the vault is locked, you are prompted to unlock it (same prompt as encrypted snippets)
- After unlock, the placeholder is decrypted and inserted

### Identifying Encrypted Placeholders

In the Placeholder Manager, encrypted custom placeholders display a **🔒** lock icon in the Type
column to distinguish them from regular custom placeholders.

When the vault is locked:
- The value field shows a "Vault locked - unlock to view or edit" message
- You cannot edit the placeholder until the vault is unlocked

### Security & Best Practices

- Encrypted placeholder values are never stored in plaintext on disk
- Like encrypted snippets, they require the vault password to access
- Use encrypted placeholders for: API keys, tokens, passwords, private URLs, confidential IDs
- See [[Placeholders]] for complete placeholder documentation

## Settings

| Setting | Key in `config.yaml` | Default |
| KDF salt | `vault.salt` | (generated at setup) |
| HMAC | `vault.hmac` | (generated at setup) |
| Recovery wrapped key | `vault.rec_wrapped_key` | (generated at setup if recovery code used) |
| Recovery salt | `vault.rec_salt` | (generated at setup if recovery code used) |
| Unlock on launch | `vault.unlock_on_launch` | `false` |
| Auto-lock timeout | `vault.auto_lock_minutes` | `15` |

All vault config is isolated under the `vault:` key in `config.yaml`. Vault operations that write
to config always preserve existing values for `unlock_on_launch` and `auto_lock_minutes`.

## v0.0.6 Compatibility

v0.0.6 databases do not have the `is_encrypted` column or the `vault_folders` table.

On first launch with v0.0.7+, `SnippetDB.__init__()` runs:

```python
self.migrate_vault_schema()        # ALTER TABLE snippets ADD COLUMN is_encrypted BOOLEAN DEFAULT 0
self.create_vault_folders_table()  # CREATE TABLE IF NOT EXISTS vault_folders (folder TEXT PRIMARY KEY)
```

Both calls are idempotent (no-op on already-upgraded databases). No data is modified. The vault
remains unconfigured until the user explicitly runs the setup wizard.

## Security Design Notes

**AES-256-GCM** provides both confidentiality and integrity. A forged or corrupted ciphertext
raises `VaultError` - the snippet cannot be silently corrupted without detection.

**PBKDF2 iteration count** of 600,000 follows NIST SP 800-132 (2024 revision) for HMAC-SHA256 on
modern hardware. This adds approximately 150 to 300 ms to unlock on a typical machine.

**Key zeroing** ensures the 32-byte key does not remain in RAM after locking. Because Python
strings are immutable, all sensitive material is handled as `bytearray` where zeroing matters.
`rec_key` is zeroed in `finally` blocks after every use.

**Timer-race protection** prevents the auto-lock daemon thread from zeroing `self.key` while a
password-change re-encryption loop is in progress. The timer is paused before the loop starts and
only reset (not resumed) on success.

**Recovery code wrapping** stores a copy of the vault key wrapped with a KDF-derived key from the
recovery code. This allows key recovery without knowing the password. The recovery code itself is
never stored - only the wrapped key and its KDF salt.

**Vault gate at the data layer** - `insert_snippet_vault_aware()` lives in `SnippetDB`, not in a
Qt signal handler. Any code path that calls it (import, drag-drop, future CLI tools) gets vault
enforcement automatically.

**No export of encrypted blobs** - the export wizard always exports decrypted plaintext. There is
no mechanism to export ciphertexts, preventing a class of attacks where exported data is later
decrypted offline.

## Implementation Map

| File | Role |
| `utils/snippet_db.py` | Schema migration, `vault_folders` table, `is_vault_folder()`, `set_snippet_encrypted()`, `insert_snippet_vault_aware()` |
| `ui/widgets/vault_setup_dialog.py` | Multi-page setup wizard; change-password and disable-vault operations (run on `QThread`) |
| `ui/widgets/vault_unlock_dialog.py` | Password / recovery-code unlock dialog |
| `ui/widgets/settings/vault_settings_page.py` | Settings panel for auto-lock timeout and unlock-on-launch |
| `ui/window.py` | Startup unlock prompt; `on_snippet_saved_vault()` signal handler for form saves |
| `ui/widgets/snippet_editor.py` | `on_snippet_moved()` - vault-aware drag-drop / folder reassignment with confirmation dialog |
| `ui/widgets/import_export_wizard.py` | `do_import()` - strips `is_encrypted`, calls `insert_snippet_vault_aware()` per entry |
