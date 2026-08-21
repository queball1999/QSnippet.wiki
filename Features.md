# Features

Explore all the powerful capabilities of QSnippet.

## Text Expansion

### Instant Snippet Insertion

Type your trigger and watch QSnippet instantly expand it into your complete snippet.

- **Automatic triggering** - Detects triggers in any application
- **Customizable triggers** - Start with special characters to avoid conflicts
- **Multiple paste methods** - Clipboard or keystroke simulation
- **Smart detection** - Only triggers on complete trigger words
- **Trigger timeout** - A live countdown in the status bar shows how long you have to finish a trigger before QSnippet forgets what you have typed so far; configurable or disabled entirely

### Pop-out Editor

Editing a long snippet in the small form field can feel cramped. Click the pop-out button next to the Snippet field to open the content in its own resizable window, then press `Ctrl+Enter` (or click Close) to apply your changes and return to the form.

### Keyboard Shortcuts

Built-in keyboard shortcuts for common actions:

```
Ctrl+N   Create new snippet
Ctrl+S   Save current snippet
Ctrl+E   Export snippets
Ctrl+I   Import snippets
Ctrl+F   Find/search snippets
Ctrl+,   Show settings dialog
Del      Delete selected snippet
F2       Rename snippet
F6       Open placeholder manager
F7       Collect diagnostic logs
F12      Show about dialog
```

## Dynamic Content with Placeholders

### Date & Time Tokens

Automatically insert current date and time in various formats:

- `{{date}}` - ISO format (2026-03-02)
- `{{date_long}}` - Full date (March 2, 2026)
- `{{time}}` - 24-hour time (14:30)
- `{{time_ampm}}` - 12-hour time (2:30 PM)
- `{{datetime}}` - Full timestamp
- `{{weekday}}` - Day name (Monday)
- `{{month}}` - Month name (March)
- `{{year}}` - Year (2026)

### Smart Context

Context-aware placeholder that adapts to the time of day:

- `{{greeting}}` - Time-based greeting (Good morning/afternoon/evening!)

### Custom Placeholders

Define your own reusable values:

- **User-defined placeholders** - Create custom `{{placeholder}}` tokens
- **Static values** - Email, phone, company name, repeated text
- **Encrypted placeholders** - Store sensitive data (API keys, passwords) encrypted in the database
- **Easy management** - Add, edit, delete from Placeholder Manager

### Dynamic Fill-In Placeholders

Prompt yourself for a fresh value every time a snippet is used:

- **`[[name]]` tokens** - Different from `{{name}}`; the value is typed at expansion time instead of stored
- **Fill-in dialog** - QSnippet pauses and asks for each field before pasting the snippet
- **Single form or step-by-step** - Show every field at once, or one at a time
- **Empty-value cleanup** - Leaving a field blank removes the stray whitespace it would otherwise leave behind

### Intellisense-Style Autocomplete

Smart autocomplete when typing placeholders:

1. Type `{{` for a value placeholder, or `[[` for a fill-in placeholder
2. See suggested placeholders
3. Arrow keys to navigate
4. Tab or Enter to insert

A single `{` or `[` does not open the popup, so ordinary typing and code containing braces or brackets is not interrupted.

## Organization & Management

### Folder System

Organize snippets via folders:

- **Unlimited folders** - Create as many as needed
- **Nested structure** - Organize by category
- **Quick access** - Expand/collapse for easy navigation
- **Automatic management** - Empty folders auto-delete

### Tags

Flexible tagging system for cross-cutting organization:

- **Multiple tags per snippet** - Comma-separated
- **Tag search** - Find all snippets with a tag
- **Tag management** - View and delete tags
- **Auto-normalization** - Tags normalized to lowercase

### Search & Filter

Powerful search capabilities:

- **Full-text search** - Search across all snippet data
- **Folder filtering** - Show only snippets in selected folder
- **Tag filtering** - Show only snippets with selected tag
- **Real-time results** - See results as you type
- **Case insensitive** - Find matches regardless of case

## Multiple Paste Methods

Choose how snippets get inserted:

### Simulate Typing (Default)

- Simulates typing each character
- Doesn't use clipboard
- Slightly slower but more compatible
- **Best for:** Most applications, including Linux and apps that block clipboard paste
- **Note:** Cannot paste special Unicode characters

### Clipboard Paste

- Copies snippet to clipboard
- Pastes into active window
- Fast, inserts the whole snippet at once
- **Best for:** Emoji or complex Unicode content
- **Note:** Overwrites current clipboard content; less reliable on Linux

See [[Paste Methods]] for detailed comparison and when to use each.

## Import & Export

### Backup Your Snippets

Export all snippets to YAML format for backup:

```yaml
snippets:
  - label: "Email Signature"
    trigger: "/sig"
    snippet: "Your name\nYour title\nCompany"
    enabled: true
    paste_style: "Clipboard"
    return_press: false
    folder: "Email"
    tags: "professional"
```

### Restore from Backup

Import YAML files to restore or migrate snippets:

1. File >> Import
2. Select .yaml file
3. Choose merge or replace
4. Confirm import

### Share Snippets

Export a category and share .yaml file with colleagues:

- Standard YAML format
- Easy to understand and edit
- Perfect for team collaboration

## Settings & Customization

### Appearance & Themes

Make QSnippet look the way you want:

- **Five built-in themes** - System, Dark, Light, Nord, and Pink
- **Accent color** - Pick a custom highlight color, or follow the system accent
- **UI scale** - Scale all text up or down, changes apply immediately
- **Font customization** - Choose the font family and fine-tune each size role (small through humongous)
- **Advanced spacing** - Adjust button padding, toggle sizes, and window sizing defaults

See the Screenshots Gallery in the main repository for a look at each theme.

### Application Behavior

Configure how QSnippet works:

- **Start at boot** - Auto-launch on system startup
- **Show UI at start** - Open window or tray on launch
- **Auto-expand folders** - Open all folders on startup
- **Enable Easter Eggs** - Enable/Disable easter eggs

### Notices & Release History

- **Disable Notices** - Globally disable the popup shown after an update
- **Release History** - Browse every past release note at any time from **Help >> Release History**, whether or not you dismissed it when it first appeared

### Backups

Automatic protection before risky operations:

- **Pre-migration backups** - Before a database format change, your snippets are backed up first automatically
- **Bundled archive** - The database copy and a YAML export are zipped together into one timestamped file
- **Backups page** - Browse past backups from **Settings >> Backups** or **Help >> Backup History**, with reveal-in-folder and open actions

## System Integration

### Works Everywhere

QSnippet works in virtually any application:

- Web browsers (Chrome, Firefox, Edge, Safari)
- Text editors (Word, Google Docs, vs Code, Notepad)
- Email clients (Outlook, Gmail, Thunderbird)
- Chat applications (Slack, Teams, Discord)
- Terminal/Command line
- Code editors and IDEs
- Custom applications
- Most games (some games may have input blocking limitations)

### System Tray

Quick access from system notification area:

- **Tray icon** - Click to show/hide window
- **Quick actions** - Right-click menu for common tasks
- **Exit option** - Graceful shutdown

### Keyboard Hook

Global keyboard monitoring:

- **Always active** - Works even with other apps in focus
- **Low latency** - Instant trigger detection
- **Respectful** - Only activates on your triggers

## Developer-Friendly

### Database Format

SQLite database for easy backup/migration:

- **Standard format** - Open with any SQLite viewer
- **Inspectable** - See snippet data directly
- **Portable** - Copy database between systems
- **Reliable** - Battle-tested database engine

### YAML Export

Human-readable YAML format:

- **Git-friendly** - Version control snippets
- **Mergeable** - Combine multiple exports
- **Text-based** - Edit in any text editor
- **Searchable** - grep or other tools

### Configuration Files

All settings in standard formats:

- **config.yaml** - Application settings
- **settings.yaml** - User preferences
- **YAML format** - Easy to edit

## Security & Privacy

### Local Storage

Complete control over your data:

- **No network access** - Snippets never leave your computer
- **No telemetry** - No usage data collection
- **No tracking** - No third-party integration
- **SQLite database** - Standard format for easy backup

### Vault Encryption

Professional-grade encryption for sensitive content:

- **AES-256-GCM encryption** - Industry-standard cipher
- **Password-protected vault** - Lock folders or individual placeholders
- **Per-folder encryption** - Mark any folder as a vault folder
- **Encrypted placeholders** - Store API keys, passwords, tokens securely
- **Auto-lock** - Automatically locks after configurable inactivity
- **Recovery codes** - Backup access without the password

### Access Control

Protect sensitive snippets:

- **Disabled snippets** - Keep sensitive ones turned off
- **Vault folders** - All snippets in folder are encrypted
- **Vault placeholders** - Individually encrypted custom placeholders
- **File permissions** - Set OS-level access controls on database file

## Special Thanks

Built with:
- **PySide6** - Qt bindings for Python
- **SQLite** - Reliable database
- **PyYAML** - YAML support
- **Pytest** - Comprehensive test suite

---

**Ready to explore?** Check out [[Quick Start]] or [[User Guide]]!
