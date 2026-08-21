# Settings & Configuration

Customize QSnippet to work exactly how you want.

## Accessing Settings

Open Settings in one of these ways:

1. **Menu:** Edit >> Settings
2. **Keyboard:** Press `Ctrl+,`

Settings apply immediately in most cases. The sidebar is organized into: **Appearance**, **General**, **Notices**, **Saving**, **Vault**, **Database**, and **Backups**.

## Appearance

### Theme

**Theme** (Dropdown)
- Options: System, Dark, Light, Nord, Pink
- **System** automatically follows your OS light/dark preference
- **Default:** System

### Accent Color

**Accent Color** (Color picker)
- Sets the highlight color used for selections and controls throughout the app
- Click the swatch to choose a custom color, or leave it on System to follow the OS accent
- **Default:** System

### UI Scale

**UI Scale** (Slider, 75-150)
- Scales all text in the application
- Changes take effect immediately, no restart needed
- **Default:** 100

### Advanced

Fine-grained control over fonts and spacing, all applied before UI scaling:

- **Font Family** (Dropdown) - Primary font used throughout the app. Default: Inter
- **Font Sizes** (Spinboxes) - Independent size for each role: Small (6-14), Medium (8-16), Large (12-20), Extra Large (14-22), Humongous (22-30)
- **Button Padding** (Spinboxes) - Horizontal and vertical padding inside buttons, 0-40px each
- **Toggle Sizes** - Width and height of the small toggle switches
- **Window Sizes** - Default width and height of the main window

See the Screenshots Gallery in the main repository for a visual comparison of the built-in themes.

## General

### Startup Behavior

**Launch at Boot** (Toggle)
- **ON:** QSnippet starts automatically when you turn on your computer
- **OFF:** Only starts when you manually launch it
- **Default:** ON

**Show UI at Start** (Toggle)
- **ON:** Opens the QSnippet window on startup
- **OFF:** Launches to system tray (stealth mode)
- **Default:** ON

### Table Behavior

**Auto-Expand Folders on Load** (Toggle)
- **ON:** All folders open when QSnippet starts
- **OFF:** Folders collapse on startup
- **Default:** OFF

**Expand on Search** (Toggle)
- **ON:** All folders automatically expand when you perform a search
- **OFF:** Folders stay in their current state when searching
- **Default:** ON

### Extra Features

**Enable Easter Eggs** (Toggle)
- **ON:** Enable hidden easter eggs in the program
- **OFF:** Disable hidden easter eggs
- **Default:** ON

### Keyboard Behavior

**Trigger Timeout** (Text field)
- How long you can pause mid-trigger before QSnippet forgets what you have typed so far, shown as a live countdown in the status bar
- Accepts a plain number of seconds, or a value with units such as `500ms` or `5s`
- Set to `off` to disable the timeout entirely
- **Default:** 5s

### Dynamic Placeholders

Controls how `[[placeholder]]` fill-in prompts are shown before pasting. See [[Placeholders#Dynamic Fill-In Placeholders]] for what these are.

**Dialog Mode** (Dropdown)
- **Single Form** - every `[[field]]` in the snippet is shown at once
- **Sequential** - fields are shown one at a time as a step-by-step wizard
- **Default:** Single Form

### Clipboard Behavior

**Clipboard Timeout** (Dropdown)
- Clears the clipboard this many seconds after a Clipboard-paste snippet is copied to it
- Options: 15, 30, 60, 120, or Off
- **Default:** 15

### Form Behavior

**Inactivity Timeout** (Dropdown)
- Automatically closes the new-snippet form after this many seconds of inactivity
- If no content has been entered the form closes silently; otherwise you are prompted to save or discard
- Options: 30, 60, 120, 300, 600, or Off
- **Default:** 60

## Notices

**Disable Notices** (Toggle)
- **ON:** Disable the popup shown after an update introduces something new
- **OFF:** Show notices and notifications
- **Default:** OFF

**Dismissed Notices** (Hidden)
- Tracks which release notices you've already seen
- Managed automatically by the application

> Dismissing a notice does not delete it. Every past release note stays available from **Help >> Release History**.

## Saving

**Navigate Home After Save** (Toggle)
- **ON:** Return to home view after saving
- **OFF:** Remain on current page after saving
- **Default:** ON

## Vault

Vault is its own settings page covering setup, auto-lock timing, password changes, and recovery codes for QSnippet's encrypted-folder feature. See [[Vault]] for the full guide.

## Database

**Database Path** (Text field with browse button)
- Custom directory for the `snippets.db` file
- Supports cloud-synced folders (Nextcloud, OneDrive, Dropbox) and network shares (SMB/NFS)
- Leave blank to use the default app data location

## Backups

Shows every automatic pre-migration backup QSnippet has taken, each as a card with a timestamp and reveal/open actions. Also reachable from **Help >> Backup History**. See the Backups entry in [[Features]] for what triggers a backup.
