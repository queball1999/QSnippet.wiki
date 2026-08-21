# User Guide

The complete guide to using QSnippet. Master all features and become a snippeting pro!

## Table of Contents

1. **Interface Overview**
2. **Creating Snippets**
3. **Managing Snippets**
4. **Using Placeholders**
5. **Organizing with Folders & Tags**
6. **Advanced Features**
7. **Import/Export**
8. **Settings**

## Interface Overview

### Main Window

The QSnippet window has three main sections:

```
┌─────────────────────────────────────────┐
│       [Home] [New] [Save] [Del] [Exit] │  ← Toolbar
├─────────────┬───────────────────────────┤
│             │                           │
│  Snippet    │   Editor Panel            │
│  List       │   - Form fields           │
│             │   - Paste method options  │
│  • Folders  │   - Switch toggles        │
│  • Snippets │                           │
│             │                           │
└─────────────┴───────────────────────────┘
```

### Toolbar Buttons

| Button | Shortcut | Purpose |
|--------|----------|---------|
| **New** | `Ctrl+N` | Create new snippet |
| **Save** | `Ctrl+S` | Save current snippet |
| **Delete** | `Del` | Delete selected snippet |
| **Exit** | `Ctrl+Q` | Close QSnippet |

### Menu Bar

- **File** - New, Save, Import, Export, Close, Exit
- **Edit** - Undo, Redo, Cut, Copy, Paste, Rename, Settings
- **Tools** - Date/Time and Context placeholders, Custom placeholders and Manage Placeholders
- **Help** - Collect Logs, Backup History, Release History, Report a Bug, Log Level, About

## Creating Snippets

### Basic Information

**Name** (Label)
- A friendly name for your snippet
- Example: "Professional Email Signature", "Python Boilerplate"
- Use clear, descriptive names for easy identification

**Trigger**
- The keyboard shortcut that activates the snippet
- Must start with: `! @ # $ % ^ & * ( ) - + = , . / < >`
- Examples: `/email`, `@greeting`, `#bug-report`
- Keep it short and memorable

**Snippet Content**
- The actual text that gets inserted
- Can be a single line or multiple paragraphs
- Type `{{` to insert value placeholders, or `[[` to insert fill-in-per-use placeholders
- Click the pop-out button next to the field to edit in a larger window

### Organization

**Folder**
- Group related snippets together
- Examples: "Email", "Code", "Support Responses"
- Default folder is "Default"
- Create folders on-the-fly while creating snippets

**Tags**
- Add multiple comma-separated tags
- Great for searching and categorizing
- Example: `email, template, professional`

### Behavior Options

**Enabled** (Toggle Switch)
- Turn snippets on/off without deleting
- Useful for temporarily disabling seasonal or specific snippets

**Press Enter After Snippet** (Toggle Switch)
- Automatically presses Enter after inserting
- Useful for:
  - Form submissions
  - Chat messages requiring Enter to send
  - Commands that need execution

**Paste Method** (Toggle Switch)
- **Simulate Typing (Off)** - Default mode; types each character individually, works reliably everywhere
- **Clipboard (On)** - Faster, but less reliable on Linux; required for emoji and complex Unicode
- See [[Paste Methods]] for detailed comparison

## Managing Snippets

### Finding Snippets

1. **Browse by Folder**
   - Click folder names in left panel
   - Snippets expand inline

2. **Search**
   - Use `Ctrl+F`
   - Searches names, triggers, content, and tags
   - Results appear instantly

### Editing

1. Click on a snippet to select it
2. Click **"Edit"** or double-click the snippet
3. Modify any field
4. Click **"Save"** or press `Ctrl+S`

### Renaming

1. Right-click on snippet >> **"Rename"** or press `F2`
2. Edit the name
3. Press Enter to confirm

### Deleting

1. Select the snippet
2. Click **"Delete"** or press `Del`
3. Confirm deletion
4. **Note:** Deletion is permanent

## Using Placeholders

Placeholders are dynamic tokens that insert contextual information. QSnippet has two kinds: value placeholders (`{{name}}`) that resolve to a stored value, and fill-in placeholders (`[[name]]`) that prompt you for a value each time the snippet is used. See [[Placeholders]] for the complete guide.

### Date/Time Placeholders

| Placeholder | Example Output | Use Case |
|-------------|----------------|----------|
| `{{date}}` | 2026-03-02 | ISO timestamps |
| `{{date_long}}` | March 02, 2026 | Formal letters |
| `{{time}}` | 14:30 | Log entries |
| `{{time_ampm}}` | 2:30 PM | User-friendly times |
| `{{datetime}}` | 2026-03-02 14:30 | Timestamps |
| `{{weekday}}` | Monday | Scheduling |
| `{{month}}` | March | Archive organization |
| `{{year}}` | 2026 | Copyright notices |

### Context Placeholders

| Placeholder | Example Output | Setup Required |
|-------------|----------------|----------------|
| `{{greeting}}` | Good Afternoon | None |

### Fill-In Placeholders

| Placeholder | Behavior |
|-------------|----------|
| `[[name]]` | Prompts you for a value in a dialog before the snippet is pasted |

### Using Placeholders in Snippets

1. Click in the Snippet field
2. Type `{{` to show the value-placeholder autocomplete popup, or `[[` for a fill-in placeholder
3. Select your placeholder
4. Or manually type the full placeholder

### Example: Customer Support Email

```
{{greeting}},

Thank you for reaching out on {{date_long}} at {{time}} about [[issue_summary]].

[Your response here]

Best regards,
[Your Name]
```

**When inserted at 3:30 PM on March 2, 2026** (after typing "a login problem" into the fill-in prompt):
```
Good Afternoon,

Thank you for reaching out on March 02, 2026 at 15:30 about a login problem.

[Your response here]

Best regards,
[Your Name]
```

## Organizing with Folders & Tags

### Folder Structure

Folders support **nested sub-folders** using `/` as a path separator. Organize snippets into a hierarchy as deep as you need:

```
Email/
  Signatures/
  Out-of-Office/
Code/
  Python/
  JavaScript/
Support/
  Common Issues/
  Escalation/
```

In the snippet list these appear as expandable tree nodes. The full folder path is stored as a slash-delimited string, for example `Email/Signatures`.

### Creating Folders

**Method 1: Right-click on empty space**
1. Right-click in snippet list
2. Select "Add Folder"
3. Enter folder name

**Method 2: Add Sub-Folder (right-click on existing folder)**
1. Right-click an existing folder
2. Select "Add Sub-Folder"
3. Enter the sub-folder name
4. The new folder is nested under the selected folder

**Method 3: While creating snippet**
1. Click Folder dropdown
2. Type a folder path using `/` for nesting (e.g. `Email/Signatures`)
3. The folder hierarchy is created automatically on save

### Renaming Folders

1. Right-click folder >> "Rename Folder" or press `F2`
2. Enter new name
3. All snippets automatically moved

### Deleting Folders

1. Right-click folder >> "Delete Folder"
2. Confirm
3. **Warning:** The folder, all its sub-folders, and all snippets inside are permanently deleted

### Tags

Tags are flexible labels without hierarchy.

**Good tag examples:**
- `email, template, professional`
- `urgent, high-priority`
- `code, python, testing`
- `seasonal, summer-only`

### Keyboard Shortcuts

| Shortcut | Action |
| -------- | ------ |
| `Ctrl+S` | Save |
| `Ctrl+F` | Find/Search |
| `Ctrl+E` | Export |
| `Ctrl+I` | Import |
| `Ctrl+,` | Settings Dialog |
| `Del` | Delete |
| `F2` | Rename |
| `F7` | Collect logs |
| `F12` | About Dialog |
| `Escape` | Cancel/Close |

## Import/Export

### Export Snippets

**Single Export:**
1. Select snippet
2. File >> **Export**
3. Choose location and filename
4. Saved as `.yaml` format

**Full Export:**
1. File >> **Export**
2. Shows all snippets
3. Choose custom filename
4. Perfect for backups!

**Export Format (YAML):**
```yaml
snippets:
  - id: 1
    label: "Email Signature"
    trigger: "/sig"
    snippet: "Your signature text"
    enabled: true
    paste_style: "Clipboard"
    return_press: false
    folder: "Email"
    tags: "professional, email"
```

### Import Snippets

1. File >> **Import**
2. Select `.yaml` file
5. Confirm import

## Settings

Access via **Edit >> Settings** or `Ctrl+,`

## Tips for Success

### Best Practices

1. **Use clear, memorable triggers**
   - `/email` instead of `/e`
   - `/todo` instead of `/t`

2. **Organize from day one**
   - Create folders before adding snippets
   - Use consistent naming conventions

3. **Include context in names**
   - "Professional Email Signature" vs "Signature"
   - "Python Function Template" vs "Template"

4. **Keep snippets focused**
   - One task per snippet
   - Combine common items in folders

5. **Use dynamic placeholders**
   - Reduces manual editing
   - Saves time on repetitive content

### Common Use Cases

- **Email:** Signatures, templates, out-of-office messages

- **Code:** Boilerplate, function stubs, import statements

- **Support:** Common responses, troubleshooting steps

- **Chat:** Frequent replies, emojis, formatted text

- **Documents:** Headers, footers, signatures, disclaimers

- **Testing:** Test data, addresses, phone numbers

## Troubleshooting

See [[Troubleshooting]] for common issues and their solutions.

## FAQ

See [[FAQ]] for frequently asked questions.
