# Snippets Management

Master the art of creating, organizing, and maintaining your snippet library.

## Creating Snippets

### Basic Snippet Creation

1. **Click "New"** button or press `Ctrl+N`
2. **Fill the form:**
   - **Name:** Descriptive label (e.g., "Professional Email Signature")
   - **Trigger:** Keyboard shortcut (e.g., `/sig`)
   - **Snippet:** The actual text content
3. **Configure options:**
   - **Folder:** Organization category
   - **Tags:** Search keywords
   - **Enabled:** On/Off toggle
4. **Click "Save"** or press `Ctrl+S`

### Snippet Fields Explained

| Field | Purpose | Example |
|-------|---------|---------|
| **Name** | Display label in list | "Email Signature" |
| **Trigger** | Keyboard shortcut | `/sig` |
| **Snippet** | Content to insert | Your signature text |
| **Folder** | Organization category | "Email" |
| **Tags** | Search keywords | "professional, signature" |
| **Enabled** | On/Off toggle | ON (checked) |
| **Press Enter** | Auto-press after insert | OFF |
| **Paste Method** | How to insert | Clipboard |

## Naming Conventions

### Good Snippet Names

Descriptive and clear:
- "Professional Email Signature"
- "Python Function Template"
- "Support: Connection Failed"

Consistent format:
- "Email: Signature"
- "Code: Python Class"
- "Support: Common Issues"

Specific trigger hints:
- Name hints at what trigger does
- Easier to remember trigger

### Naming to Avoid

Too vague:
- "Signature" (which one?)
- "Email" (too generic)
- "Template" (template for what?)

Inconsistent:
- Mix different conventions
- Makes organization hard
- Difficult to maintain

## Trigger Design

### Best Practices for Triggers

### 1. Use Clear Patterns

**Email triggers:**
```
/email-sig      Professional signature
/email-oor      Out of office reply
/email-thankyou Thank you message
```

**Code triggers:**
```
#py-class       Python class template
#js-function    JavaScript template
#sql-query      SQL query template
```

**Support triggers:**
```
@help-network   Network troubleshooting
@help-install   Installation help
@help-crash     Crash troubleshooting
```

### 2. Keep Consistency

- All email: Use `/email-`
- All code: Use `#code-` or `#py-`
- All support: Use `@help-`

### 3. Memorable Triggers

Remember: You type these many times!

Easy to remember:
- `/email` (obvious)
- `#bug` (short)
- `@greet` (clear)

Hard to remember:
- `/x1y2z` (random)
- `#abcdefg` (too long)
- `@q` (too short, forget what it is)

### 4. Special Character Selection

All valid trigger start characters: `` ! @ # $ % ^ & * ( ) - + = , . / < > ``

Choose based on usage context:

| Char | Best For | Pros |
|------|----------|------|
| `/` | Code, tech | Resembles path notation |
| `@` | Professional | Email symbol, easy to type |
| `#` | Tags, code | Hash/pound, intuitive |
| `$` | Money, variables | Finance, code refs |
| `!` | Urgent, alerts | Exclamation, grabs attention |
| `+` | Addition, extras | Positive, extension |
| `-` | Difference, removal | Negative, separation |
| `.` | Abbreviations | Familiar dot notation |
| `,` | Lists, sequences | Quick to type |

## Organizing with Folders

### Nested Folder Structure

Folders in QSnippet are **hierarchical** - you can nest sub-folders as deep as you need. Folder paths are stored as slash-delimited strings, e.g. `Email/Signatures` or `Code/Python/Django`.

```
Email
├── Signatures
└── Out-of-Office
Code
├── Python
└── JavaScript
Support
├── Common Issues
└── Escalation
```

Anything you would previously have handled with naming conventions like `Email - Signatures` can now be a proper nested folder.

### Naming Folders

Clear, singular or plural:
- "Email" or "Emails"
- "Code" or "Code Templates"
- "Support" or "Support Responses"

With nested folders you can now be as granular as you like without long workaround names:
- `Email/Signatures` instead of "Email - Signatures"
- `Code/Python` instead of "Code - Python"

Avoid vague names:
- "Stuff", "Misc", "Temp" - makes finding snippets harder later

### Folder Operations

**Create root folder:**
1. Right-click on empty space in the list
2. Select "Add Folder"
3. Enter name
4. Press Enter

**Create sub-folder:**
1. Right-click an existing folder
2. Select "Add Sub-Folder"
3. Enter name
4. The folder is nested under the selected folder

**Create via form:**
1. Open the snippet form
2. Type a slash-delimited path in the Folder field (e.g. `Email/Signatures`)
3. Intermediate folders are created automatically on save

**Rename folder:**
1. Right-click folder
2. Select "Rename Folder"
3. Enter new name
4. Press Enter
5. Snippets and sub-folders automatically move to the new path

**Delete folder:**
1. Right-click folder
2. Select "Delete Folder"
3. Confirm the action
4. **Warning:** The folder, all its sub-folders, and all snippets inside are permanently deleted

## Using Tags Effectively

### Tag Strategies

**By attribute:**
```
professional, personal, client
active, archived, deprecated
urgent, high-priority, low-priority
```

**By content type:**
```
template, boilerplate, response
script, query, format
shortcut, expansion, macro
```

**By project/context:**
```
projectA, projectB, freelance
email, code, design
```

**By season/time:**
```
holiday, summer, winter
seasonal, annual, weekly
temporary, permanent
```

### Tag Best Practices

Keep consistent naming:
- "python" not "py" and "python"
- "email" not "EMAIL" and "Email"
- Lowercase normalizes automatically

Multiple tags per snippet:
```
Tags: professional, email, template, client-response
```

Use sparingly:
- 2-5 tags per snippet ideal
- Too many tags = hard to filter
- Keep tag list manageable

Avoid:
- Overly specific tags (defeats purpose)
- Too many tags (becomes noise)
- Inconsistent naming

### Tag Management

**View all tags:**
1. Edit >> Settings
2. Go to Tags section
3. See complete list

**Delete unused tag:**
1. Settings >> Tags
2. Right-click tag
3. Select "Delete Tag"
4. Removed from all snippets

**Search by tag:**
1. Use search feature
2. Type tag name
3. Shows all with that tag

## Editing & Maintenance

### Edit Existing Snippet

1. **Select** the snippet from list
2. **Click "Edit"** or double-click snippet
3. **Modify** any fields
4. **Click "Save"** or press `Ctrl+S`

### Copy/Duplicate Snippet

1. **Select** the snippet
2. **Right-click** >> "Duplicate"
3. **Edit** the copy
4. **Change trigger** (must be unique)
5. **Save** the new snippet

**Use case:**
- Create variants of template
- Different triggers, same base
- Save time, maintain consistency

### Rename Snippet

1. **Select** the snippet
2. **Press F2** or right-click >> "Rename"
3. **Edit name** (just the label, not trigger)
4. **Press Enter**

### Delete Snippet

1. **Select** the snippet
2. **Press Delete** or click "Delete" button
3. **Confirm** deletion
4. **Warning:** Deletion is permanent (no undo)

**Safety tip:** Export before deleting important snippets!
