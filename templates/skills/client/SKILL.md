---
name: client
description: "Load client or prospect context from organized folders. Use when the user mentions 'load client', 'client context', 'pull up [client name]', 'prospect context', or wants to quickly load all relevant information about a specific client or prospect before working on their account."
---

# Client -- Load Client/Prospect Context

Takes a client or prospect name as argument. Finds the matching folder and loads all relevant context for working on that account.

## Matching Logic

1. Read `workspace-config.md` in the workspace root to identify the role folder that handles client/prospect work. Look for a role that contains `clients/` and/or `prospects/` subdirectories.
2. If no `workspace-config.md` exists, scan the workspace root for directories containing `clients/` or `prospects/` subfolders.
3. Search the discovered `clients/` folder then `prospects/` folder for a directory whose name contains the argument (case-insensitive, partial match -- e.g., `yvonne` matches `yvonne-liao`).
4. If no match found, list all available clients and prospects and ask the user to clarify.
5. If multiple matches found, list the matches and ask the user to clarify.
6. Determine status: **Client** if found in `clients/`, **Prospect** if found in `prospects/`.

## Load Order

Once matched, load context in this order. If a file doesn't exist at any step, skip silently and note its absence in the final inventory.

### Step 1: Relationship State
Read `prospect-persona.md` from the matched folder. This is the most critical for communication calibration.

### Step 2: Background
Read `research-dossier.md` from the matched folder. If not found, look for `design-research.md`. Absorb the contents for context but do NOT regurgitate them in the output.

### Step 3: Recent Activity
- Find the latest file (by name or date) in `call-reviews/` subfolder
- Find the latest file in `follow-up-drafts/` subfolder
- If neither exists, check for `meeting notes/` subfolder and load the latest file from there

### Step 4: Related Tasks
Scan the `Tasks.md` file in the role folder that contains this client for any mentions of the client/prospect name (case-insensitive). Surface all matching task items.

### Step 5: NotebookLM Reference
Read `.notebook-ref.md` if it exists in the matched folder. Note the notebook ID for potential activation during the session.

## Output Format

```
## Client Loaded -- [Display Name]

**Status:** Client / Prospect
**Last interaction:** [Date -- from latest call review or follow-up filename/content]

**Commitments:**
-> We owe: [extracted from -> markers in unchecked task items]
<- They owe: [extracted from <- markers in unchecked task items]
(If no commitment markers found: "No outstanding commitments.")

**Active tasks:**
- [Matching items from Tasks.md]
(If none: "No matching tasks found.")

**Persona:** [2-3 most actionable communication points -- highlight reel, not the full file]
(If no persona file: "No persona file found.")

**Notebook:** [ID] available for research queries.
(If no .notebook-ref.md: omit this line)

**Also in folder:** [List files/subfolders NOT already loaded -- creative deliverables, transcripts, older versions -- so the user knows what's available on demand]

Ready to work on [Name].
```

Keep the output tight. The research dossier contents are absorbed silently -- don't repeat them. The persona gets 3 bullets max highlighting the most actionable communication points.
