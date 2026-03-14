# Features

Explore all the powerful capabilities of QSnippet.

## Text Expansion

### Instant Snippet Insertion

Type your trigger and watch QSnippet instantly expand it into your complete snippet.

- **Automatic triggering** - Detects triggers in any application
- **Customizable triggers** - Start with special characters to avoid conflicts
- **Multiple paste methods** - Clipboard or keystroke simulation
- **Smart detection** - Only triggers on complete trigger words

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

- `{date}` - ISO format (2026-03-02)
- `{date_long}` - Full date (March 2, 2026)
- `{time}` - 24-hour time (14:30)
- `{time_ampm}` - 12-hour time (2:30 PM)
- `{datetime}` - Full timestamp
- `{weekday}` - Day name (Monday)
- `{month}` - Month name (March)
- `{year}` - Year (2026)

### Smart Context

Context-aware placeholders that adapt to your configuration:

- `{greeting}` - Time-based greeting (Good morning/afternoon/evening!)
- `{location}` - Your configured location

### Intellisense-Style Autocomplete

Smart autocomplete when typing placeholders:

1. Type `{` in the snippet field
2. See suggested placeholders
3. Arrow keys to navigate
4. Tab or Enter to insert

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

### Clipboard Paste (Recommended)

- Copies snippet to clipboard
- Pastes into active window
- Fast and reliable
- **Best for:** Most applications
- **Note:** Overwrites current clipboard content

### Keystroke Simulation

- Simulates typing each character
- Doesn't use clipboard
- Slightly slower but more compatible
- **Best for:** Apps that block clipboard paste
- **Note:** Cannot paste special Unicode characters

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

### Application Behavior

Configure how QSnippet works:

- **Start at boot** - Auto-launch on system startup
- **Show UI at start** - Open window or tray on launch
- **Auto-expand folders** - Open all folders on startup
- **Enable Easter Eggs** - Enable/Disable easter eggs

### Notices

- **Disable Notices** - Globally diasable notices.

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
- **Encrypted storage** - Optional encryption of database
- **No telemetry** - No usage data collection
- **No tracking** - No third-party integration

### Access Control

Protect sensitive snippets:

- **Disabled snippets** - Keep sensitive ones turned off
- **Private folder** - Create secure folder for sensitive content
- **File permissions** - Set OS-level access controls
- **Database backup** - Encrypt backup files

## Special Thanks

Built with:
- **PySide6** - Qt bindings for Python
- **SQLite** - Reliable database
- **PyYAML** - YAML support
- **Pytest** - Comprehensive test suite

---

**Ready to explore?** Check out [[Quick Start]] or [[User Guide]]!
