---
name: export
description: "Export Claude's messages from the current session to clipboard as clean plain text. Use this skill whenever the user wants to copy, export, grab, or save Claude's output — whether it's the last message, a specific previous message, multiple messages, or the entire conversation. Trigger on: 'export', 'copy this', 'copy that', 'grab that', 'copy to clipboard', 'save this output', 'export last message', 'export all messages', 'copy the response about X', 'grab what you just said', 'I need to copy this', or any request that involves getting Claude's terminal output into a usable format elsewhere. Also trigger when the user expresses frustration about copy-paste from the terminal."
---

# Export to Clipboard

Copy-pasting from Claude Code's terminal mangles formatting — rendered markdown, ANSI codes, and line wrapping all conspire to make the pasted result unreadable. This skill bypasses that entirely by extracting the raw content, converting it to clean plain text, and putting it straight on the clipboard via `pbcopy`.

## What to Export

The user will tell you what they want. Interpret naturally:

| User says | What to grab |
|---|---|
| "export last message" / "copy that" / "grab what you said" | Your most recent response |
| "export last 3 messages" | Your last 3 responses |
| "export all messages" / "export everything" | All your responses in the session |
| "export the part about X" / "copy the section on authentication" | Scan your responses, find the one(s) discussing X |
| "export from the code review onwards" | All your responses from that point forward |
| "export my messages too" / "export the full conversation" | Both user and assistant messages |

If ambiguous, ask. Don't guess.

**What counts as a "message":** Only your (assistant) text responses, unless the user explicitly asks for their messages too. Never include:
- Tool calls or tool results (Read, Bash, Grep, Edit, Write, etc.)
- System messages or reminders
- Skill invocation mechanics

If the user exported "the full conversation," include user messages labeled with `[User]:` and your responses labeled with `[Claude]:` so the dialogue reads clearly.

## How to Clean the Text

The goal is text that looks good when pasted into Slack, an email, a Google Doc, or a plain text editor. Convert markdown to readable plain text:

**Headers:** Strip `#` markers. Keep the text. Add a blank line before and after for visual separation.
```
Before: ## Key Findings
After:  Key Findings
```

**Bold / Italic:** Strip `**`, `__`, `*`, `_` markers. Keep the text as-is.
```
Before: This is **critical** and *important*
After:  This is critical and important
```

**Bullet lists:** Convert `- ` and `* ` to `- `. Preserve indentation for nested lists.

**Numbered lists:** Keep as-is (they're already plain text friendly).

**Code blocks:** Remove the triple-backtick fences and any language identifier. Keep the code indented by 4 spaces so it's visually distinct from prose.
````
Before: ```python
        def hello():
            print("hi")
        ```
After:      def hello():
                print("hi")
````

**Inline code:** Strip backticks. Keep the text.
```
Before: Use the `export` command
After:  Use the export command
```

**Links:** Convert `[text](url)` to `text (url)`. If the link text IS the URL, just keep the URL once.
```
Before: Check [the docs](https://example.com)
After:  Check the docs (https://example.com)
```

**Tables:** Preserve markdown table formatting — it's already readable as plain text.

**Horizontal rules:** Convert `---` or `***` to a blank line.

**Blockquotes:** Strip `> ` prefix. Keep the text.

**Line width:** Do not hard-wrap lines. Let the destination application handle wrapping.

## How to Deliver

After cleaning the text, pipe it to `pbcopy`:

```bash
echo -n '<cleaned text>' | pbcopy
```

For multi-line content, use a heredoc to avoid shell escaping issues:

```bash
pbcopy << 'CLIPBOARD_EOF'
<cleaned text here>
CLIPBOARD_EOF
```

After copying, confirm with a brief message like:

> Copied to clipboard — last message, 47 lines.

or

> Copied to clipboard — 3 messages (the API integration discussion), 124 lines.

Include what was copied and roughly how much, so the user knows it worked without having to paste and check.

## Edge Cases

- **Empty or very short content:** If the identified message is just "Done." or similar, still copy it — don't second-guess.
- **Multiple matches for "the part about X":** Show the user what you found and ask which one(s) they want.
- **Very long content:** Copy it all. Don't truncate. If it's genuinely enormous (like exporting an entire multi-hour session), mention the size but still copy.
- **Code-heavy responses:** The 4-space indent for code blocks is important — it's the main visual cue that something is code vs. prose in a plain text context.
