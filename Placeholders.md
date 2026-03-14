# Placeholders & Dynamic Content

Make your snippets even more powerful with dynamic placeholders that insert contextual information automatically.

## What Are Placeholders?

Placeholders are special tokens wrapped in curly braces `{}` that get replaced when your snippet is inserted.

### Example

**Snippet with placeholders:**
```
Support ticket created on {date} at {time}
From: {location}
Greeting: {greeting}
```

**When inserted at 2:30 PM on March 2, 2026:**
```
Support ticket created on 2026-03-02 at 14:30
From: San Diego, CA
Greeting: Good Afternoon
```

## Date & Time Placeholders

Automatically insert current date and time in various formats.

### Available Tokens

| Token | Format | Example |
|-------|--------|---------|
| `{date}` | ISO 8601 | 2026-03-02 |
| `{date_long}` | Full text | March 02, 2026 |
| `{time}` | 24-hour | 14:30 |
| `{time_ampm}` | 12-hour | 2:30 PM |
| `{datetime}` | Full | 2026-03-02 14:30 |
| `{weekday}` | Day name | Monday |
| `{month}` | Month name | March |
| `{year}` | Year | 2026 |
| `{hour}` | Hour (24-hr) | 14 |
| `{minute}` | Minute | 30 |
| `{second}` | Second | 07 |

### Examples in Context

**Log Entry Snippet:**
```
[{datetime}] ERROR: {error_message}
```

**Email Header:**
```
Date: {date_long}
Time: {time_ampm}
```

**Report Header:**
```
Monthly Report - {month} {year}
Generated: {date} at {time}
```

## Smart Context Placeholders

Context-aware tokens that adapt to your settings and environment.

### Greeting Placeholder

`{greeting}` - Time-based greeting that changes throughout the day.

| Time | Output |
|------|--------|
| 5:00 AM - 10:59 AM | Good Morning |
| 11:00 AM - 4:59 PM | Good Afternoon |
| 5:00 PM - 9:59 PM | Good Evening |
| 10:00 PM - 4:59 AM | Hello |

**Example:**
```
{greeting}! Hope you're having a great day.
```

**At 10 AM:** `Good Morning! Hope you're having a great day.`

**At 3 PM:** `Good Afternoon! Hope you're having a great day.`

### Location Placeholder

> Not currently working, will default to `Unknown Location`

`{location}` - Your configured location.

**Setup:**
1. Edit >> Settings
2. Find "Location"
3. Enter your city or region
4. Save

**Example:**
```
---
From: {location}
Date: {date}
---
```

**Output (if location is "San Diego, CA"):**
```
---
From: San Diego, CA
Date: 2026-03-02
---
```

## Inserting Placeholders

### Method 1: Autocomplete (Recommended)

1. Click in the Snippet field
2. Type `{` (opening brace)
3. Autocomplete menu appears
4. Use arrow keys to navigate
5. Press Enter to insert

### Method 2: Manual Entry

1. Type or paste the full placeholder
2. Example: `{date}`, `{greeting}`, `{location}`
3. QSnippet recognizes and replaces it

### Method 3: Menu Insertion

1. Click Menu >> Tools
2. Select Date/Time category
3. Choose token (e.g., "Date")
4. Inserted at cursor position

## Nesting & Combining

Snippets can reference other snippets, letting you build reusable building blocks that compose into larger ones. To embed a snippet, use its trigger wrapped in curly braces - for example, `{/day}`.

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
- `{name}`
- `{location}`
- `{email}`
- `{phone}`

These start blank by default so you can fill in your own values.

### Examples

Common uses for custom placeholders:
- **Email addresses** - `{work_email}` → `john.doe@company.com`
- **Contact info** - `{phone}` → `(555) 123-4567`
- **Company details** - `{company_name}` → `Acme Corp`
- **Repeated text** - `{legal_disclaimer}` → Your standard disclaimer text
- **Internal codes** - `{project_id}` → `PRJ-2026-001`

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
Email: {work_email}
Phone: {phone}
Company: {company_name}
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
4. It inserts as `{placeholder_name}` in the Snippet field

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
- **Case-sensitive:** `{email}` and `{Email}` are different
- **No conflicts with system placeholders** - Can't use reserved names like `{date}`, `{time}`, `{greeting}`, etc.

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
Email: {sales_email}
Phone: {sales_phone}
Response time: {response_time}
```

**Output when triggered:**
```
For sales inquiries, reach us at:
Email: sales@company.com
Phone: 1-800-SALES-CO
Response time: 24 hours
```

## Partial Support

### Limited in Simulate Typing Mode

Some placeholders work better with Clipboard paste method:

| Placeholder | Clipboard | Simulate Typing |
|-------------|-----------|-----------------|
| Date/Time tokens | Supported | Supported |
| `{greeting}` | Supported | Supported |
| `{location}` | Supported | Supported |
| Special chars | Works | Limited support |

## Placeholder Reference

### Quick Reference Table

```
DATE & TIME
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
{date}          >> 2026-03-02
{date_long}     >> March 02, 2026
{time}          >> 14:30
{time_ampm}     >> 2:30 PM
{datetime}      >> 2026-03-02 14:30
{weekday}       >> Monday
{month}         >> March
{year}          >> 2026
{hour}          >> 14
{minute}        >> 30
{second}        >> 07

CONTEXT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
{greeting}      >> Good Afternoon
{location}      >> Unknown Location

CUSTOM (User-Defined)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
{your_name}     >> Custom value (example)
{company}       >> Custom value (example)

See "Custom Placeholders" section above for details
```

## Troubleshooting

### Placeholder Not Replacing

**Problem:** Placeholder appears in output unchanged

**Solutions:**
1. Check spelling - `{date}` not `{Date}` (case matters)
2. Verify spacing - No spaces in `{ date }`
3. Check braces - Must be curly `{}` not square `[]`
4. Try Clipboard method - Simulate Typing mode has limitations

### Wrong Date/Time

**Problem:** Placeholder shows incorrect date or time

**Solutions:**
1. Check system clock - Verify computer time is correct
2. Check timezone - Set correct timezone in Settings
3. Restart QSnippet - May need refresh
4. Check locale - System locale affects date format

### Location Not Showing

**Problem:** `{location}` shows blank or default

**Solutions:**
1. Set location in Settings >> Placeholders
2. Save settings (important!)
3. Restart QSnippet if newly configured
4. Check for typos in location field

---

See [[Features]] for other capabilities or [[User Guide]] for more details.
