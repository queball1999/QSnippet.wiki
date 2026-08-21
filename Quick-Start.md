# Quick Start Guide

Get QSnippet up and running.

## Installation

### Windows

1. Download the latest `.exe` installer from the [Releases page](https://github.com/queball1999/QSnippet/releases)
2. Double-click to run the installer
3. Follow the on-screen prompts
4. QSnippet will launch automatically after installation

A portable `.zip` build is also available if you would rather not run an installer.

### Linux

1. Download the latest `.deb` package from the [Releases page](https://github.com/queball1999/QSnippet/releases)
2. Open terminal and navigate to the download folder
3. Run: `sudo dpkg -i <downloaded-file>.deb`
4. Launch from your applications menu or run `qsnippet`

## Your First Snippet (2 minutes)

### Step 1: Open QSnippet
- Look for the QSnippet icon in your system tray
- Or launch it from your applications menu

### Step 2: Create a New Snippet
1. Click the **"New"** button or press `Ctrl+N`
2. Fill in the form:
   - **Name:** "Email Signature"
   - **Trigger:** `/sig` (starts with special character!)
   - **Snippet:** Your email signature text
   - Leave other options at defaults for now
3. Click **"Save"**

### Step 3: Test It
1. Open any text application (email, document, chat)
2. Type `/sig` and pause
3. Your signature appears automatically!

## Understanding Triggers

Your trigger is the keyboard shortcut that activates your snippet.

### Requirements
- **Must start with a special character:** `! @ # $ % ^ & * ( ) - + = , . / < >`
- **1-255 characters long**
- **No spaces allowed**

### Examples
```
/email      >> Email template
@greeting   >> Personalized greeting
#todo       >> Todo list template
$address    >> Your address
+contact    >> Contact info
```

### Why Special Characters?
Special characters ensure QSnippet only triggers on your custom shortcuts, not during normal typing. For example, if your trigger was `greeting`, it would activate every time you typed the word "greeting"!

## Paste Methods

QSnippet offers two ways to insert snippets:

### Simulate Typing (Default)
- Types each character individually - no clipboard involved
- Works reliably across platforms, including Linux
- **Best for:** General use, games, terminals, any app that blocks clipboard paste

### Paste From Clipboard
- Copies snippet to clipboard and pastes it instantly
- Faster for large snippets, and supports emoji and full Unicode
- Less reliable on Linux due to Wayland/X11 clipboard inconsistencies
- **Best for:** Emoji-heavy snippets or large blocks of text on Windows

To change for a snippet:
1. Select the snippet
2. Toggle the "**Paste From Clipboard**" switch
3. Save

See [[Paste Methods]] for a full comparison.

## Next Steps

Congratulations! You've created your first snippet!

Now explore:
- **[[Snippets Management]]** - Organize with folders and tags
- **[[Placeholders]]** - Make snippets dynamic with {{date}}, {{time}}, etc.
- **[[User Guide]]** - Learn all features in detail

## Tips & Tricks

| Tip | Description |
|-----|-------------|
| **Use folders** | Organize snippets into categories like "Email", "Code", "Support" |
| **Add tags** | Tag snippets with keywords for quick searching |
| **Keyboard shortcuts** | Use `Ctrl+N` (new), `Ctrl+S` (save), `Del` (delete) |
| **Press Enter** | Toggle "Press Enter After Snippet" for snippets that need auto-submit |
| **Disable snippets** | Turn off snippets temporarily with the toggle switch |
| **Pop-out editor** | Click the pop-out button next to the Snippet field for a bigger editing window |

---

Ready to dive deeper? Check out the [[User Guide]] for advanced features!
