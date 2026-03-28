# Claude Code Workspace Starter

Set up a personalized Claude Code workspace in one command.

## Install

```bash
git clone [repo-url] ~/cc-starter && mkdir -p ~/.claude/commands && cp ~/cc-starter/commands/setup.md ~/.claude/commands/setup.md
```

Then open Claude Code and type:

```
/setup
```

That's it. The setup walks you through everything.

## What You Get

**Phase 1: Core Setup** (~5 min, required)
Personalized workspace files: who you are, what you do, how Claude should help you. Creates role-specific folders with task tracking.

**Phase 2: Session Tracking** (~2 min, recommended)
`/prime` loads your context at session start. "Close session" logs what happened at the end. Continuity between sessions.

**Phase 3: Intelligence Reports** (~3 min, optional)
Automated daily/weekly/monthly/quarterly analysis of your work patterns, decisions, and growth. Each level synthesizes the one below it.

**Phase 4: Skills** (~1 min each, optional)
Browse and install productivity tools: presentation builder, multi-perspective analysis, research pipelines, code auditing, and more.

## Re-running Setup

Run `/setup` again anytime to:
- Add phases you skipped
- Install more skills
- Add new roles
- Reconfigure existing settings

## What's Inside

```
commands/setup.md          -- The setup command (copied to ~/.claude/commands/)
templates/                 -- All file templates used during setup
skill-catalog.md           -- Full skill catalog with descriptions and install instructions
examples/                  -- Sample outputs so you know what to expect
```

## Requirements

- Claude Code installed and working
- macOS (for LaunchAgent automation in Phase 3; other phases work on any OS)

## Removing Everything

After setup, check `[workspace]/.setup-manifest.md` for a list of every file created and removal instructions.
