# Paste Methods

QSnippet offers two ways to insert snippets. **Simulate Typing is the default** because it is the most reliable across platforms and use cases.

## Overview

| Feature | Simulate Typing | Clipboard |
|---------|-----------------|-----------|
| **Reliability** | High - works everywhere | Hit or miss (especially on Linux) |
| **Speed** | Fast | Faster |
| **Default** | Yes | No |
| **Special chars** | Limited (ASCII-safe) | Full support |
| **Unicode / Emoji** | May fail | Full support |
| **Clipboard impact** | None | Overwrites clipboard |
| **Games / Terminals** | Works | May fail |
| **Linux support** | Reliable | Hit or miss |

## Simulate Typing (Default)

### How It Works

1. QSnippet simulates pressing each character key individually
2. Characters are typed naturally into the active field
3. Behaves exactly like manual typing - no paste operation involved

### Advantages

- **Most reliable** - works in virtually any field that accepts keyboard input
- **Linux friendly** - not affected by Wayland or X11 clipboard inconsistencies
- **Clipboard safe** - your clipboard contents are never touched
- **No paste detection** - applications cannot distinguish it from real typing
- **Game and terminal compatible** - works where clipboard paste is blocked

### Disadvantages

- **Slightly slower** - types character by character (still imperceptible for short snippets)
- **Limited Unicode** - accented characters, symbols, and emoji may not reproduce correctly
- **No emoji support** - multi-byte characters are unreliable

### When to Use

- **General use** - the right choice for most situations (it's the default for a reason)
- **Linux systems** - always prefer Simulate Typing when clipboard behavior is uncertain
- **Games** - most games block clipboard paste
- **Terminals** - command-line interfaces work best with typed input
- **Security fields** - password or form fields that restrict paste
- **Any app blocking clipboard** - Simulate Typing bypasses these restrictions

### Example

```
Terminal $ █

You type: /command
Result: QSnippet types [c][o][m][m][a][n][d] ...
```

## Clipboard Paste

### How It Works

1. Snippet is copied to your system clipboard
2. A paste command is executed (`Ctrl+V`)
3. Snippet appears in the active field

### Advantages

- **Faster** - entire snippet inserted at once, no per-character delay
- **Full Unicode support** - emoji, accented characters, and symbols all work
- **Complex text** - formatting is preserved in rich text editors

### Disadvantages

- **Less reliable** - depends on the OS clipboard stack behaving correctly
- **Unreliable on Linux** - Wayland and some X11 configurations cause inconsistent behavior; snippets may not paste or may paste incorrectly
- **Overwrites clipboard** - whatever you had copied is replaced
- **Blocked by some apps** - games, terminals, and security apps often prevent clipboard paste

### When to Use

- **Emoji or special Unicode** - when your snippet contains characters that Simulate Typing cannot handle
- **Large snippets** - where per-character typing speed matters noticeably
- **Windows, known-good environments** - where clipboard paste has been confirmed to work reliably

### Example

```
You have: [Text I copied earlier]

You type: /email
Result: [Email template inserted instantly]
Clipboard now contains: [Email template]
Previous clipboard content is gone
```

## Changing Paste Method

### For an Individual Snippet

1. **Select** the snippet you want to modify
2. **Edit** the snippet (double-click or click Edit)
3. Find the **"Paste From Clipboard"** toggle
   - **ON** = Clipboard method
   - **OFF** = Simulate Typing (default)
4. **Save** your changes

### For Multiple Snippets

1. **Select multiple** snippets (Ctrl+Click)
2. **Right-click** >> "Properties"
3. Change paste method
4. **Save all**

### Default Setting

To change the default for new snippets:

1. **Edit** >> **Settings**
2. Find **"Default Paste Method"**
3. Choose Simulate Typing or Clipboard
4. **Save Settings**

## Special Character Support

### Simulate Typing - ASCII-Safe

Works reliably for standard characters. Complex Unicode is not guaranteed:

```
Reliable:
- Standard ASCII: a-z, A-Z, 0-9
- Common punctuation: !@#$%^&*()-_+=
- Brackets: {}, [], ()

Unreliable:
- Accented letters: ñ, é, ü (varies by OS/keyboard layout)
- Unicode symbols: ©, ™, €
- Emoji: Not supported
```

### Clipboard - Full Unicode

No character limitations (when clipboard paste works):

```
Supported:
- Everything Simulate Typing supports
- Accented characters: ñ, é, ü
- Full Unicode: 中文, Arabic, etc.
- Emoji: Full support
- Symbols: ©, ™, €
```

> **Note:** On Linux, even Clipboard's Unicode advantages are moot if the paste itself fails.
> Prefer Simulate Typing unless you specifically need emoji or complex Unicode **and** have
> confirmed clipboard paste works in your environment.

## Performance

### Speed

**Clipboard** is faster overall since the snippet is inserted in one operation:

- Clipboard insertion: ~50-150ms regardless of snippet length
- Simulate Typing: ~10ms per character - a 50-character snippet takes ~500ms

### Practical Impact

For short snippets (under ~30 characters) the difference is imperceptible. For long snippets, Clipboard will feel noticeably quicker - but only if it works reliably in your environment.

## Troubleshooting

### Simulate Typing Not Working

**Problem:** Nothing appears, or wrong characters are typed.

**Solutions:**
1. Ensure the target window is focused before typing the trigger
2. Check that keyboard hook permissions are granted
3. Verify your keyboard layout matches what QSnippet expects
4. Some games may require special configuration - try whitelisting the app

### Clipboard Paste Not Working

**Problem:** Snippet is copied but nothing is pasted, or only part of it appears.

**Solutions:**
1. On Linux, this is common - switch to Simulate Typing
2. Check that clipboard access permission is granted to QSnippet
3. Ensure the target window is focused before triggering
4. Try a different application to confirm it is app-specific vs. system-wide

### Emoji or Special Characters Broken

**Problem:** Emoji appear as `?` or are missing entirely.

**Solutions:**
1. If using Simulate Typing: switch to Clipboard - emoji require it
2. If using Clipboard on Linux and it fails: there is no reliable workaround; avoid emoji in snippets where possible
3. If using Clipboard on Windows and it fails: check for clipboard manager conflicts

### Clipboard Content Overwritten Unexpectedly

**Problem:** You triggered a snippet and lost clipboard content you needed.

**Solutions:**
1. Switch that snippet to Simulate Typing - your clipboard is never touched
2. Use Undo (`Ctrl+Z`) immediately after triggering to recover the original content
3. Use a clipboard manager app to preserve history

## Best Practices

| Scenario | Recommended | Reason |
|----------|-------------|--------|
| General use | Simulate Typing | Reliable everywhere |
| Linux systems | Simulate Typing | Clipboard unreliable |
| Games | Simulate Typing | Clipboard blocked |
| Terminals | Simulate Typing | Typed input preferred |
| Password / secure fields | Simulate Typing | Paste often blocked |
| Emoji / Unicode snippets | Clipboard | Simulate Typing cannot handle it |
| Large snippets (Windows) | Clipboard | Faster insertion |

**Key rule:** If in doubt, leave it as Simulate Typing (the default). Only switch to Clipboard when you have a specific reason - emoji, complex Unicode, or confirmed clipboard reliability in your environment.

## Technical Details

### Simulate Typing

```
QSnippet:
1. Reads each character from the snippet
2. Generates a platform-specific key press event
3. Active window receives each key event in sequence
4. Characters appear as if typed manually
```

**Platform support:**
- Windows: Native Win32 key event API
- Linux: X11 (XTest extension) or uinput device

**Limitations:**
- Modifier combinations (Ctrl+char, Alt+char) are not supported in snippet content
- Dead key sequences (e.g., `´` + `e` → `é`) may not work depending on keyboard layout

### Clipboard Paste

```
QSnippet:
1. Copies snippet content to system clipboard
2. Sends Ctrl+V keystroke to active window
3. Window pastes clipboard contents
4. Platform-specific behavior applies
```

**Platform support:**
- Windows: Native clipboard API - reliable
- Linux (X11): xclip/xdotool-based - varies by desktop environment
- Linux (Wayland): wl-clipboard-based - inconsistent across compositors

## FAQ

**Q: Which method should I use?**
A: Simulate Typing (the default). It is the most reliable option across platforms. Only switch to Clipboard if you specifically need emoji or complex Unicode support and you know clipboard paste works in your environment.

**Q: Why does QSnippet default to Simulate Typing instead of Clipboard?**
A: Clipboard paste is faster, but it is unreliable - especially on Linux, where Wayland and X11 clipboard behavior varies significantly. Simulate Typing works wherever your keyboard works.

**Q: Will Clipboard Paste replace my clipboard contents?**
A: Yes, it replaces your current clipboard contents. Use Simulate Typing if you want to preserve what you have copied.

**Q: Can I mix methods across snippets?**
A: Yes! Each snippet has its own paste method setting. Mix and match as needed.

**Q: Why does Simulate Typing fail with emoji?**
A: Emoji are multi-byte Unicode code points. Simulate Typing sends one character event at a time, which breaks the multi-byte sequence. Use Clipboard for emoji when possible.

**Q: Clipboard paste works on Windows but not Linux - why?**
A: The clipboard stack on Linux (especially under Wayland) is fragmented. Different compositors implement clipboard access differently, and QSnippet cannot guarantee consistent behavior. Simulate Typing bypasses the clipboard entirely and is the recommended default on Linux.

---

**Need more help?** See the [[FAQ]] or [[Troubleshooting]] pages.
