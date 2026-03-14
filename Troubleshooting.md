# Troubleshooting

Having issues with QSnippet? This page covers the most common problems and quick fixes.

> **Don't see your issue here?** [Submit a GitHub issue](https://github.com/queball1999/QSnippet/issues) with a description of the problem, your OS, and logs collected with `F7`.

## Snippet Not Expanding

**The trigger is typed but nothing happens.**

1. Make sure the snippet is **enabled** - check that the toggle is ON in the snippet list
2. Double-check the **trigger spelling** - it must match exactly, including the leading special character
3. **Click into the text field** first - the cursor must be active in the target field before typing
4. Try the trigger in a plain text app (e.g. Notepad, gedit) to rule out app-specific blocking
5. Check that QSnippet is **running** - look for the tray icon; if it's missing, relaunch the app

If it works in some apps but not others, see [Snippet Works Somewhere But Not Here](#snippet-works-somewhere-but-not-here) below.

## Snippet Expands with Wrong or Garbled Text

**The trigger fires but the output is incorrect, cut off, or contains strange characters.**

- **Wrong snippet:** Verify the correct snippet is enabled and no other snippet shares a similar trigger
- **Garbled characters / emoji broken:** This is a paste method issue - see [[Paste Methods]] for guidance. Emoji and complex Unicode require Clipboard paste, which may itself be unreliable on Linux
- **Characters cut off:** Try switching the snippet's paste method; Clipboard inserts all at once while Simulate Typing may drop characters under high system load

## Snippet Works Somewhere But Not Here

**The trigger expands in Notepad but fails in a specific app.**

Some applications block clipboard paste or restrict keyboard input. This is expected behavior.

- Switch that snippet to **Simulate Typing** - it bypasses clipboard restrictions and works anywhere keyboard input is accepted
- Games and terminals almost always require Simulate Typing
- If Simulate Typing also fails, the application is likely blocking all synthetic input (common in anti-cheat software)

See [[Paste Methods]] for a full breakdown of when each method applies.

## High CPU Usage

**QSnippet is using more CPU than expected.**

1. **Restart QSnippet** - close it from the tray and relaunch; this is usually enough
2. **Check for a recursive snippet loop** - if the spike started immediately after triggering a snippet, you may have two snippets that embed each other (e.g. `/a` contains `{/b}` and `/b` contains `{/a}`). Check any recently edited snippets for circular references and remove them
3. If the issue persists, **collect logs** with `F7` and [submit an issue](https://github.com/queball1999/QSnippet/issues) with your system info

## Application Running Slowly

**The UI feels sluggish or search is slow.**

- This can happen with very large snippet libraries. Try **disabling snippets** you rarely use rather than deleting them
- If search is slow, **optimize the database:** export all snippets, delete them from QSnippet, then re-import - this defragments the database
- Restarting QSnippet clears any in-memory buildup

## Settings Corrupted or App Won't Start After Update

**QSnippet crashes on startup with a "fatal error" message, especially after an app update.**

This usually happens when settings are out of sync with the current version. Settings files may contain old format or outdated values.

**Quick Fix:**
1. Close QSnippet completely
2. Delete your settings file:
   - **Windows:** `C:\Users\[YourUsername]\AppData\Local\QSnippet\settings.yaml`
   - **Linux:** `~/.local/share/qsnippet/settings.yaml`
3. Restart QSnippet - it will regenerate settings with defaults

**What you'll lose:** Custom setting preferences (all snippets are safe - they're stored separately)

**What you'll keep:** All your snippets, folders, and tags remain untouched

## QSnippet Won't Start

**The application doesn't open at all.**

1. Check if QSnippet is already running in the background - look for a tray icon
2. Try running as Administrator (Windows) or checking permissions (Linux)
3. If the issue is related to settings, see [Settings Corrupted or App Won't Start After Update](#settings-corrupted-or-app-wont-start-after-update) above
4. Collect logs if any are written, then [submit an issue](https://github.com/queball1999/QSnippet/issues)
5. As a last resort, uninstall, restart, and reinstall

## Snippets Disappeared

**Snippets that existed are no longer visible.**

1. Check the **folder filter** - you may have a folder selected that hides others; switch to "All"
2. Use **search** (`Ctrl+F`) to look for the snippet by name or trigger
3. If they are truly gone, restore from your last export backup

> **Tip:** Export regularly (`File >> Export`) so you always have a backup to restore from.

## Still Having Issues?

1. Press **`F7`** to collect logs
2. Note your OS, QSnippet version, and the exact steps to reproduce
3. [Open a GitHub issue](https://github.com/queball1999/QSnippet/issues) - include the logs and description

---

Also check the [[FAQ]] for quick answers to common questions.
