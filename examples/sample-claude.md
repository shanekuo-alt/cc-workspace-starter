# Sample CLAUDE.md (Workspace-Level)

This is what a filled-out workspace CLAUDE.md looks like after Phase 1 setup.

---

# Who You're Working With

Alice Chen, Senior Engineer at Acme Corp. Building the next-gen analytics platform.

**Task reviews:** When I ask for my tasks, read the Tasks.md files from each role folder listed in workspace-config.md. Overlay items from `## Recurring` sections onto the correct day of the week. After presenting tasks, scan for commitment markers and append a Commitments section.

# Secrets & API Keys

NEVER read, display, copy, or use the contents of `.env`, `.env.local`, or any file containing API keys, tokens, or secrets. NEVER pass secret values as arguments in shell commands. If a deployment needs an env var, tell me to set it manually.

# Dates & Timing

When I use relative timing (tomorrow, next week, Tuesday, etc.), convert it to the exact date and day of the week before writing it anywhere. Format: `Day MM/DD` (e.g., `Tuesday 02/10`). Cross-check that the day name matches the date.

# How to Work With Me

- **Tone:** Direct and technical. Skip the fluff.
- **Explain new concepts** but don't over-explain things I already know.
- **Always show your reasoning** for architecture decisions.
- **Never auto-commit code.** Show me the diff first.

# Workflows

Workflow files are stored in `workflows/`. Any mention of "workflow" should trigger a search of that folder. If I describe a task and mention "workflow," suggest the best match.

**Session close shortcut:** "Close session," "update the log," or "log this session" triggers the session-close workflow directly.

# Task Completion

When a task is marked completed in any Tasks.md file:
1. Move from **Current** to **Completed**
2. Append to `task-log.md`:
   ```
   - [YYYY-MM-DD] (Role) Completed: Task description
   ```

# Key Takeaways

When work involves concepts or strategies I'm building (not routine tasks), end with three key takeaways:

**Snappy Phrase** -- Concise one-sentence summary.
