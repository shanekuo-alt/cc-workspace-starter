---
name: dump
description: "Process brain dump files -- unstructured thoughts from voice-to-text or quick notes -- and route each thought to the right location in your workspace. Use when the user mentions 'brain dump', 'process my dump', 'sort my thoughts', 'process notes', or has unstructured content that needs to be organized into their workspace structure."
---

# Brain Dump Processor

Process all brain dump files across workspaces, organize each thought into the right location, and clear the dumps when done.

## Instructions

Follow these steps exactly:

### Step 1: Discover role folders and brain dump files

Read `workspace-config.md` in the workspace root to identify all role folders. For each role folder, check for a `Brain Dump.md` file.

If no `workspace-config.md` exists, scan the workspace root for directories that contain a `Brain Dump.md` file and use those as role folders.

If a brain dump file is empty or contains only whitespace, skip it and note that it was empty. If ALL brain dumps are empty, say so and stop.

### Step 2: For each non-empty brain dump, parse into discrete chunks

Each brain dump will be a stream-of-consciousness text (likely from voice-to-text). Break it into discrete, self-contained thoughts/insights. A "chunk" is one idea, observation, task, reminder, or note -- even if it's expressed across multiple sentences.

Clean up each chunk:
- Fix obvious speech-to-text artifacts (filler words, false starts, repetition)
- Preserve the original meaning and tone exactly -- do NOT rewrite or editorialize
- Keep it concise but don't strip nuance
- If a chunk references another chunk, keep them together as one

### Step 3: For each chunk, determine the best destination

Look at the folder structure within the workspace that the brain dump belongs to. Read the existing files and subfolders to understand what lives where.

**Routing rules:**
- Match the chunk to the most specific existing file or subfolder where it fits
- If a chunk is about a specific client or project, look for a matching subfolder (e.g., `clients/[client-name]/`, `projects/[project-name]/`)
- If a chunk fits an existing file, append it to that file under an appropriate section
- If the chunk fits an existing subfolder but no specific file, identify or create the right file within that subfolder

**Cross-workspace routing:** If a thought dumped in one workspace clearly belongs to a different one (e.g., a design thought accidentally dumped in a sales brain dump), route it to the correct workspace.

### Step 4: Present the routing plan for approval

Before making any changes, present a clear summary:

```
## Brain Dump Processing Plan

### [Workspace Name] -- [X] chunks found

1. **[Short label for chunk]**
   > [The cleaned-up chunk text]
   -> Destination: `[file path]`
   -> Action: [Append to existing file / Create new section / New file needed]

2. ...
```

For any chunk where no good destination exists, flag it:

```
**No clear destination:**
   > [chunk text]
   -> Suggested new file: `[proposed path]`
   -> Suggested file purpose: [what this file would hold]
   -> Alternative: [another option if applicable]
```

Ask: **"Does this routing look right? Any chunks you want redirected?"**

Wait for confirmation before proceeding.

### Step 5: Execute the routing

After approval:
- Append chunks to existing files, placing them in the most logical section
- When appending, add a blank line before the new content for readability
- If a new file needs to be created, create it with a clear heading and the chunk as its first content
- If a chunk goes into an existing file that has sections/headers, place it under the most relevant section

### Step 5b: Update task log for new tasks

If any chunks were routed to a `Tasks.md` file (added as new tasks), append a timestamped entry for each to `task-log.md` in the workspace root using this format:

```
- [YYYY-MM-DD] (Role) Added: Task description
```

Role should match the role folder name. The "Added:" prefix distinguishes new tasks from completed ones in the log.

### Step 6: Append to brain dump log

After routing all chunks, append a new dated entry to `brain-dump-log.md` in the workspace root. Use Obsidian-compatible formatting if the workspace is an Obsidian vault.

**Format:**

Prepend the new entry directly below the `# Brain Dump Log` heading (reverse chronological -- newest on top):

```
---

## YYYY-MM-DD

### [Workspace Name]
1. **[Short label]** -- [cleaned chunk text] -> [[relative/path/to/file#Section Heading]]

### [Workspace Name]
2. **[Short label]** -- [cleaned chunk text] -> [[relative/path/to/file]]
```

**Rules:**
- Use `[[wikilink]]` syntax for all destination paths so they're clickable in Obsidian
- Paths should be relative to the vault/workspace root
- If the chunk was placed under a specific heading within a file, include the heading anchor: `[[path/to/file#Heading Name]]`
- If the chunk was placed at the end of a file with no specific heading, just use the file link: `[[path/to/file]]`
- Group chunks by workspace under H3 headers
- Only include workspaces that had chunks to process
- Number chunks sequentially across all workspaces within the entry

### Step 7: Clear the brain dumps

After all chunks have been successfully routed, clear each brain dump file that was processed -- replace its contents with an empty string. Leave the file itself in place.

### Step 8: Summary

Report what was done:

```
## Brain Dump Complete

- **[Role 1]:** [X] chunks routed ([list destinations])
- **[Role 2]:** [X] chunks routed ([list destinations])
- **New files created:** [list any]
- **Items needing your input:** [list any unresolved items]
```
