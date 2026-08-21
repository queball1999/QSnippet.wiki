# FAQ - Frequently Asked Questions

Quick answers to the most common questions about QSnippet.

## Getting Started

### What is QSnippet?

QSnippet is a text expansion tool that lets you create keyboard shortcuts that expand into full text snippets. Type a trigger (like `/email`) and it instantly inserts your email signature or other pre-written text.

**Perfect for:**
- Email signatures and templates
- Repetitive text you type daily
- Code boilerplate
- Support responses
- Frequently used text

### How much does QSnippet cost?

QSnippet is **free and open source**! No subscription, no hidden costs, no ads.

### What are the system requirements?

- **Windows 10/11** or **Linux** (Debian and Ubuntu supported)
- **100MB** disk space for installation

### Is QSnippet safe?

Yes! QSnippet is:
- Open source (audit the code yourself)
- Locally stored (no cloud sync)
- No telemetry (no tracking)
- No external connections (offline capable)
- Free and legitimate

## Installation & Setup

### How do I install QSnippet?

1. **Windows:** Download .exe installer and run it
2. **Linux:** Download .deb package and run: `sudo dpkg -i qsnippet.deb`
3. Run through installation wizard
4. Launch from installed location

See [[Quick Start]] for detailed install steps.

### Can I run QSnippet on Mac?

Not yet. Currently supports:
- Windows 10/11
- Linux (Debian and Ubuntu)

### Can I move my snippets between computers?

Yes! Use **Import/Export:**
1. On source: File >> Export (saves `.yaml` file)
2. Transfer file to new computer
3. On dest: File >> Import (loads `.yaml` file)

All snippets restored on new computer.

### Do I need internet to use QSnippet?

No. QSnippet works completely **offline**. Your snippets are stored locally and never sent anywhere.

## Creating Snippets

### What characters can I use for triggers?

Triggers must start with a special character:

**Can use:** `! @ # $ % ^ & * ( ) - + = , . / < >`

**Cannot use:** Letters or numbers must start, no spaces

**Examples:**
- `/email`, `@greeting`, `#todo` (valid)
- `email`, `123trigger`, `my snippet` (invalid)

### Can I have spaces in snippets?

Yes! Your snippet content can have:
- Spaces
- Multiple lines
- Paragraph breaks

**Only restriction:** Trigger cannot have spaces. Trigger is the keyboard shortcut, snippet content is unrestricted.

### Can I use the same trigger twice?

No. Triggers must be unique. If you try creating a duplicate:
- QSnippet warns you
- Updates the existing snippet
- Does not create a second one

**Tip:** Use descriptive triggers to avoid confusion:
- `/email-signature` not `/sig`
- `/python-class` not `/class`

### How long can a snippet be?

Snippets have no hard length limit, but we recommend keeping them under 2,000 characters for optimal performance.

### Can I include images in snippets?

> Feature may be coming soon.

Not Currently. But you can:
- Create snippet with text description
- Use placeholders for dynamic data
- Link to image location
- Manually attach images after pasting

### Can I include code with special characters?

Yes! Code with special chars works great:
- Punctuation: `!`, `@`, `#`, etc.
- Brackets: `{}`, `[]`, `()`
- Symbols: `->`, `=>`, `::`
- Most Unicode characters

Works best with **Clipboard paste method**.

## Using Snippets

### Why does my trigger sometimes not work?

**Common reasons:**

1. **Snippet is disabled** >> Check toggle switch is ON
2. **Typo in trigger** >> Type exactly as defined
3. **Window not focused** >> Click in text field first
4. **App blocks keyboard** >> Try Simulate Typing method or different app
5. **Wrong special char** >> Verify starts with special character

See [[Troubleshooting]] for detailed solutions.

### Can I use QSnippet this app?

**Works in most apps:**
- Web browsers (Chrome, Firefox, Edge, Safari)
- Word processors (Word, Google Docs, LibreOffice)
- Email (Gmail, Outlook, Thunderbird)
- Chat (Slack, Teams, Discord, Telegram)
- Text editors (VS Code, Sublime, Notepad++)
- Terminals (PowerShell, Bash, Zsh)

**May not work in:**
- Some games (input blocking)
- Certain security applications
- Apps with strict permission requirements

**Solution:** Try Simulate Typing paste method or different trigger.

### Can I paste without using clipboard?

Yes! Use **Simulate Typing paste method:**
1. Edit snippet
2. Ensure "Simulate Typing" is selected (toggle Off)
3. Save
4. Snippet typed naturally without clipboard

**Trade-off:** Slightly slower, no emoji/complex Unicode support.

## Organization

### How many snippets can I have?

Unlimited! Performance stays fast up to tens of thousands of snippets. Beyond that, you may notice some slowdown depending on your hardware and how you use search.

### Should I use folders or tags?

**Use both!** They work differently:

**Folders:**
- Hierarchical nested structure (e.g. `Email/Signatures`)
- Browse by category using the tree view
- One folder path per snippet

**Tags:**
- Cross-cutting labels that span multiple folders
- Multiple tags per snippet
- Group by keyword regardless of folder location

**Example:**
```
Folders >> Email/Signatures, Code/Python
Tags    >> professional, urgent, template
```

### How do I organize 1000+ snippets?

**Best practices:**

1. **Use nested folders:**
   - `Email/Signatures`, `Email/Responses`
   - `Code/Python`, `Code/JavaScript`
   - `Support/Network`, `Support/Installation`

2. **Use tags liberally:**
   - Professional, Urgent, Template
   - Seasonal, Project-based
   - Searchable

3. **Archive old snippets:**
   - Export rarely used
   - Disable seasonal
   - Delete outdated

4. **Use search:**
   - Find by name, trigger, content
   - Filter by tag
   - Search beats browsing

## Placeholders & Dynamic Content

### What placeholders are available?

**Date/Time:**
- `{{date}}` - ISO format (2026-03-02)
- `{{date_long}}` - Full text (March 02, 2026)
- `{{time}}` - 24hr (14:30)
- `{{time_ampm}}` - 12hr (2:30 PM)
- `{{datetime}}` - Full timestamp
- `{{weekday}}`, `{{month}}`, `{{year}}`

**Context:**
- `{{greeting}}` - Time-based hello (e.g., "Good Morning", "Good Afternoon")

**Fill-in (typed fresh each time):**
- `[[name]]` - Prompts you for a value in a dialog before the snippet is pasted

See [[Placeholders]] for complete list.

### Why don't placeholders work in Keystroke mode?

**Limitation:** Some placeholders work better with Clipboard:

- Date/Time placeholders: Works fine
- Text placeholders: Works fine
- Complex Unicode: Keystroke fails (use Clipboard)

**Solution:** Switch to Clipboard paste method for best results.

### Can I use placeholders in trigger?

No, triggers must be literal text. But you can:
- Use trigger to insert snippet with placeholders
- Snippet content includes dynamic placeholders
- Result is customized per insertion

**Example:**
```
Trigger: /date
Snippet: Report created {{date}} at {{time}}
Result: Report created 2026-03-02 at 14:30
```

## Import/Export

### What format do exports use?

Exports are **YAML format** (`.yaml` files):

```yaml
snippets:
  - label: "Email Signature"
    trigger: "/sig"
    snippet: "Your text here"
    enabled: true
    folder: "Email"
    tags: "professional"
```

### Can I share exports with others?

Yes! Export file is just YAML:

1. Export your snippets
2. Share `.yaml` file
3. Others import file
4. They get all your snippets

### How do I backup my snippets?

**Easiest method:**

1. File >> Export
2. Choose location (e.g., Dropbox, cloud drive)
3. Save the `.yaml` file
4. This is your complete backup

**Restore if needed:**

1. File >> Import
2. Select backed up `.yaml` file
3. All snippets restored

**Tip:** Export regularly! Especially between app updates.

## Paste Methods

### What's the difference between paste methods?

| Method | Speed | Reliability | Unicode | Clipboard |
|--------|-------|-------------|---------|-----------|
| **Simulate Typing** | Fast | High - works everywhere | Limited | Not affected |
| **Clipboard** | Faster | Hit or miss (especially Linux) | Full | Affected |

See [[Paste Methods]] for detailed comparison.

### Which method should I use?

**Simulate Typing** (the default) works reliably across platforms, including Linux.

**Use Clipboard if:**
- Your snippet contains emoji or complex Unicode that Simulate Typing cannot handle
- You are pasting a very large snippet and speed matters
- You prefer snippets stored in clipboard.

### Why are special characters broken in Simulate Typing?

**Reason:** Simulate Typing sends one character event at a time. Multi-byte characters (emoji, accented letters) need multiple bytes together and break when sent individually.

**Solution:** Use Clipboard paste method for emoji or complex Unicode - but note it may be unreliable on Linux.

## Settings & Customization

### Where are my snippets stored?

**Windows:**
```
C:\Users\[YourUsername]\AppData\QSnippet\snippets.db
```

**Linux:**
```
~/.local/share/qsnippet/snippets.db
```

### Does QSnippet track me?

**No tracking at all:**
- No analytics
- No telemetry
- No external connections
- No user IDs or accounts

Your snippets stay yours, locally.

### Can I encrypt my snippets?

Yes. QSnippet has a built-in **Vault**: mark any folder as a vault folder and everything inside it is encrypted with AES-256-GCM, locked behind a password (plus an optional recovery code). Individual custom placeholders can be encrypted the same way, for things like API keys or passwords used across multiple snippets.

Set it up from **Settings >> Vault >> Set Up Vault**. See [[Vault]] for the full guide.

## Features & Capabilities

### Can I use QSnippet on mobile?

Not currently. QSnippet supports:

- Windows desktop
- Linux desktop

Currently not supported:

- Mac desktop
- Mobile (not planned)

### Is QSnippet open source?

Yes! Licensed under [GPL-3.0](https://github.com/queball1999/QSnippet#GPL-3.0-1-ov-file). Check the GitHub repository to:
- View source code
- Contribute improvements
- Report bugs
- Request features

---

## Miscellaneous

### I found a bug. How do I report it?

1. Press `F7` to collect logs
2. Note exact steps to reproduce
3. Create [issue](https://github.com/queball1999/QSnippet/issues) on GitHub
4. Include logs and description
5. Include your OS and version

### Can I contribute to QSnippet?

Yes! QSnippet is open source:
- Fork on GitHub
- Create improvements
- Submit pull requests
- Report bugs
- Suggest features

### Is there a dark mode?

QSnippet follows your system theme automatically. If your system is set to dark mode, QSnippet will match it.

### Can I customize keyboard shortcuts?

No.

See [[User Guide]] for full shortcut list.

## Still Have Questions?

- **Need help?** Check [[User Guide]] for detailed instructions
- **Having issues?** See [[Troubleshooting]] guide
- **Want to explore features?** Read [[Features]] overview
- **Learning placeholders?** Check [[Placeholders]] guide
- **Want to encrypt sensitive snippets?** See the [[Vault]] guide
