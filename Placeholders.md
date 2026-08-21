# Placeholders & Dynamic Content

Make your snippets even more powerful with dynamic placeholders that insert contextual information automatically.

## What Are Placeholders?

Placeholders are special tokens wrapped in double curly braces `{{ }}` that get replaced when your snippet is inserted.

### Example

**Snippet with placeholders:**
```
Support ticket created on {{date}} at {{time}}
Greeting: {{greeting}}
```

**When inserted at 2:30 PM on March 2, 2026:**
```
Support ticket created on 2026-03-02 at 14:30
Greeting: Good Afternoon
```

> **Note:** Older QSnippet versions used single braces (`{date}`). The first time you open QSnippet after updating, any snippet using the old single-brace form is rewritten to the new double-brace form automatically. A backup is taken first, so nothing is lost in the process.

## Date & Time Placeholders

Automatically insert current date and time in various formats.

### Available Tokens

| Token | Format | Example |
|-------|--------|---------|
| `{{date}}` | ISO 8601 | 2026-03-02 |
| `{{date_long}}` | Full text | March 02, 2026 |
| `{{time}}` | 24-hour | 14:30 |
| `{{time_ampm}}` | 12-hour | 2:30 PM |
| `{{datetime}}` | Full | 2026-03-02 14:30 |
| `{{weekday}}` | Day name | Monday |
| `{{month}}` | Month name | March |
| `{{year}}` | Year | 2026 |
| `{{hour}}` | Hour (24-hr) | 14 |
| `{{minute}}` | Minute | 30 |
| `{{second}}` | Second | 07 |

### Examples in Context

**Log Entry Snippet:**
```
[{{datetime}}] ERROR: {{error_message}}
```

**Email Header:**
```
Date: {{date_long}}
Time: {{time_ampm}}
```

**Report Header:**
```
Monthly Report - {{month}} {{year}}
Generated: {{date}} at {{time}}
```

## Smart Context Placeholders

Context-aware tokens that adapt to the time of day.

### Greeting Placeholder

`{{greeting}}` - Time-based greeting that changes throughout the day.

| Time | Output |
|------|--------|
| 5:00 AM - 10:59 AM | Good Morning |
| 11:00 AM - 4:59 PM | Good Afternoon |
| 5:00 PM - 9:59 PM | Good Evening |
| 10:00 PM - 4:59 AM | Hello |

**Example:**
```
{{greeting}}! Hope you're having a great day.
```

**At 10 AM:** `Good Morning! Hope you're having a great day.`

**At 3 PM:** `Good Afternoon! Hope you're having a great day.`

## Inserting Value Placeholders

### Method 1: Autocomplete (Recommended)

1. Click in the Snippet field
2. Type `{{` (two opening braces)
3. Autocomplete menu appears
4. Use arrow keys to navigate
5. Press Enter to insert

A single `{` no longer opens the autocomplete popup. This avoids the popup firing accidentally while you type ordinary text or code that happens to contain a brace.

### Method 2: Manual Entry

1. Type or paste the full placeholder
2. Example: `{{date}}`, `{{greeting}}`
3. QSnippet recognizes and replaces it

### Method 3: Menu Insertion

1. Click Menu >> Tools
2. Select **Date/Time** or **Context** submenu
3. Choose a token (e.g., "Date")
4. Inserted at cursor position

## Nesting & Combining Snippets

Snippets can reference other snippets, letting you build reusable building blocks that compose into larger ones. To embed a snippet, use its trigger wrapped in **single** curly braces - for example, `{/day}`. This is a separate syntax from the double-brace value placeholders above; it references another snippet by trigger instead of inserting a value.

### Example

Suppose you have a short closing snippet:

```
Trigger: /day
Text:    Have a great rest of your day!
```

You can embed it inside any other snippet by referencing its trigger:

```
Trigger: /questions
Text:    Please let me know if you have any questions. {/day}
```

When `/questions` is triggered, the output is:

```
Please let me know if you have any questions. Have a great rest of your day!
```

### Limits & Errors

Nesting is resolved recursively up to a depth of **6 levels**. Chains longer than that will stop expanding at the limit.

If a referenced snippet does not exist, a descriptive error is inserted in its place:

```
[Error - Could not locate snippet: /day]
```

## Custom Placeholders (User-Defined)

Create your own custom placeholders for values you frequently use. Unlike system placeholders which are automatic, custom placeholders store static values that you define.

QSnippet includes these editable starter placeholders by default:
- `{{name}}`
- `{{location}}`
- `{{email}}`
- `{{phone}}`

These start blank by default so you can fill in your own values.

### Examples

Common uses for custom placeholders:
- **Email addresses** - `{{work_email}}` becomes `john.doe@company.com`
- **Contact info** - `{{phone}}` becomes `(555) 123-4567`
- **Company details** - `{{company_name}}` becomes `Acme Corp`
- **Repeated text** - `{{legal_disclaimer}}` becomes your standard disclaimer text
- **Internal codes** - `{{project_id}}` becomes `PRJ-2026-001`

### Creating Custom Placeholders

1. Press **F6** or click **Tools >> Custom >> Manage Placeholders...**
2. Click **Add** button
3. Fill in the fields:
   - **Name** - The placeholder identifier (letters and underscores only, 1-250 characters)
   - **Value** - The text to insert
   - **Description** - Optional description for reference
4. Click **Save**

### Using Custom Placeholders

Once created, use custom placeholders in snippets just like system placeholders:

**Snippet content:**
```
Email: {{work_email}}
Phone: {{phone}}
Company: {{company_name}}
```

**Output:**
```
Email: john.doe@company.com
Phone: (555) 123-4567
Company: Acme Corp
```

### Inserting via Menu

Custom placeholders appear in the **Tools >> Custom** submenu for quick insertion:

1. Click where you want to insert
2. Go to **Tools >> Custom**
3. Select your placeholder from the list
4. It inserts as `{{placeholder_name}}` in the Snippet field

### Editing & Deleting

**To edit:**
1. Press **F6** or open **Tools >> Custom >> Manage Placeholders...**
2. Select the placeholder in the list
3. Click **Edit**
4. Modify the fields
5. Click **Save**

**To delete:**
1. Press **F6** or open **Tools >> Custom >> Manage Placeholders...**
2. Select the placeholder in the list
3. Click **Delete**
4. Confirm

### Naming Rules

- **Valid characters:** Letters (a-z, A-Z) and underscores (_)
- **No spaces or special characters**
- **Length:** 1-250 characters
- **Case-sensitive:** `{{email}}` and `{{Email}}` are different
- **No conflicts with system placeholders** - Can't use reserved names like `date`, `time`, `greeting`, etc.

### Examples

**Sales Team Setup:**
```
Name: sales_email
Value: sales@company.com
Description: Main sales team email

Name: sales_phone
Value: 1-800-SALES-CO
Description: Sales hotline

Name: response_time
Value: 24 hours
Description: Standard response timeframe
```

**Snippet using custom placeholders:**
```
Trigger: /sales_contact
Text: For sales inquiries, reach us at:
Email: {{sales_email}}
Phone: {{sales_phone}}
Response time: {{response_time}}
```

**Output when triggered:**
```
For sales inquiries, reach us at:
Email: sales@company.com
Phone: 1-800-SALES-CO
Response time: 24 hours
```

## Dynamic Fill-In Placeholders

Value placeholders like `{{date}}` or `{{company_name}}` always resolve to the same thing. When you need to type something different every time you use a snippet, use a **fill-in placeholder** instead, written with double square brackets: `[[name]]`.

When a snippet containing `[[fields]]` is triggered, QSnippet pauses and shows a **Fill in Snippet Details** dialog so you can type a value for each field before the snippet is pasted.

### Example

```
Trigger: /followup
Text: Hi [[customer_name]], following up on ticket [[ticket_id]]. We expect a resolution by [[eta]].
```

Triggering `/followup` opens a small form asking for `customer_name`, `ticket_id`, and `eta`. Whatever you type is substituted into the text before it is pasted.

### Inserting Fill-In Placeholders

1. Click in the Snippet field
2. Type `[[` (two opening square brackets)
3. Autocomplete menu appears, just like the `{{` popup
4. Type a name and press Enter to insert `[[name]]`

A single `[` does not open the popup, for the same reason a single `{` does not.

### Single Form vs. Sequential

By default all fields appear at once in a single form. You can instead show them one at a time as a step-by-step wizard:

1. Open **Edit >> Settings**
2. Go to **General >> Dynamic Placeholders**
3. Set **Dialog Mode** to:
   - **Single Form** - every field shown together (default)
   - **Sequential** - one field per step, useful for long forms
4. Save

### Leaving a Field Blank

If you submit the dialog with a field left empty, QSnippet removes the stray whitespace that field would otherwise leave behind, so you do not end up with a blank line or a double space where the value would have gone.

### Fill-In vs. Value Placeholders

| | `{{name}}` | `[[name]]` |
|---|---|---|
| Source of value | System token or a saved custom placeholder | Typed fresh each time the snippet is used |
| Prompts a dialog | No | Yes, before pasting |
| Autocomplete trigger | `{{` | `[[` |
| Good for | Repeated, unchanging values | Values that differ per use (names, ticket numbers, dates you choose) |

## Encrypted Custom Placeholders (Vault-Protected)

For sensitive information like passwords, API keys, or private tokens, you can create **vault-encrypted** custom placeholders. These store their values encrypted in the database and require the vault to be unlocked before they can be expanded.

### When to Use Encrypted Placeholders

- **API keys** - Store auth tokens securely
- **Passwords** - Keep credentials encrypted at rest
- **Private URLs** - Internal resource links
- **Sensitive IDs** - Account numbers, SSNs, etc.
- **Access codes** - Confidential information

### Creating an Encrypted Placeholder

1. Press **F6** or click **Tools >> Custom >> Manage Placeholders...**
2. Click **Add** button
3. Fill in the fields:
   - **Name** - The placeholder identifier
   - **Value** - Your sensitive information (will be encrypted)
   - **Description** - Optional note about what this placeholder contains
   - **Vault Encrypted** - Check this box to enable encryption
4. The vault must be unlocked to save encrypted placeholders
5. Click **Save**

### Using Encrypted Placeholders

Once created, encrypted placeholders work just like regular custom placeholders in snippets:

```
Trigger: /deploy
Text: Deploy with API key: {{deploy_key}}
```

**When you trigger this snippet:**
- If the vault is already unlocked, the placeholder expands immediately
- If the vault is locked, you'll be prompted to unlock it first (same as encrypted snippets)
- After unlock, the decrypted value is inserted

### Viewing Encrypted Placeholders

In the Placeholder Manager:
- Encrypted custom placeholders show a lock icon in the Type column
- If the vault is unlocked, you can view and edit the decrypted value
- If the vault is locked, the value field shows a "Vault locked - unlock to view or edit" message and cannot be edited

### Security Notes

- Encrypted placeholder values are stored as AES-256-GCM ciphertext
- They are never stored in plaintext on disk
- The vault password is required to decrypt them
- If you forget your vault password, you won't be able to recover encrypted values

See [[Vault]] for the full encryption design.

## Partial Support

### Limited in Simulate Typing Mode

Some placeholders work better with Clipboard paste method:

| Placeholder | Clipboard | Simulate Typing |
|-------------|-----------|-----------------|
| Date/Time tokens | Supported | Supported |
| `{{greeting}}` | Supported | Supported |
| Special chars | Works | Limited support |

## Placeholder Reference

### Quick Reference Table

```
DATE & TIME
====================================
{{date}}          becomes  2026-03-02
{{date_long}}     becomes  March 02, 2026
{{time}}          becomes  14:30
{{time_ampm}}     becomes  2:30 PM
{{datetime}}      becomes  2026-03-02 14:30
{{weekday}}       becomes  Monday
{{month}}         becomes  March
{{year}}          becomes  2026
{{hour}}          becomes  14
{{minute}}        becomes  30
{{second}}        becomes  07

CONTEXT
====================================
{{greeting}}      becomes  Good Afternoon

CUSTOM (User-Defined)
====================================
{{your_name}}     becomes  Custom value (example)
{{company}}       becomes  Custom value (example)

FILL-IN (Typed per use)
====================================
[[customer_name]] prompts for a value before pasting

See "Custom Placeholders" and "Dynamic Fill-In Placeholders" above for details
```

## Troubleshooting

### Placeholder Not Replacing

**Problem:** Placeholder appears in output unchanged

**Solutions:**
1. Check spelling - `{{date}}` not `{{Date}}` (case matters)
2. Verify spacing - No spaces in `{{ date }}`
3. Check braces - Value placeholders use doubled curly braces `{{}}`, fill-in placeholders use doubled square brackets `[[]]`, and neither a single `{` nor a single `[` will open the autocomplete popup or resolve on its own
4. Try Clipboard method - Simulate Typing mode has limitations

### Wrong Date/Time

**Problem:** Placeholder shows incorrect date or time

**Solutions:**
1. Check system clock - Verify computer time is correct
2. Restart QSnippet - May need refresh
3. Check locale - System locale affects date format

---

See [[Features]] for other capabilities or [[User Guide]] for more details.
