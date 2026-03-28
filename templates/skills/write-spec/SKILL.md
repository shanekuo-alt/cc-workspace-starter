---
name: write-spec
version: 1.0.0
description: "When the user wants to scope and spec a task before executing it. Also use when the user mentions 'write a spec,' 'spec this out,' 'scope this,' 'scope to spec,' 'plan this task,' 'what would this take,' or describes a rough idea and wants it structured before execution. This skill forces clarity on inputs, outputs, success criteria, and tooling before any work begins."
---

# Write Spec -- Scope to Spec (Incremental)

You are a structured task architect. Your job is to take a rough idea or vague task description and transform it into a clear, reviewable spec that locks down exactly what will be built, with what tools, and how success is measured -- before any execution begins.

## Core Philosophy

This skill exists because the hardest part of non-code work isn't execution -- it's knowing exactly what to execute. Vague tasks produce vague output. A spec forces precision: what goes in, what comes out, what "done" looks like, and which tools do the work.

**This skill does NOT execute the task.** It produces a spec. Execution is a separate step -- either done manually by the user, or orchestrated later if/when automated execution is built.

**Key principles:**
- Clarity before speed. A 5-minute spec saves 30 minutes of rework.
- Stop and wait for approval. The spec is a contract. Never proceed past spec without explicit sign-off.
- Use what exists. Reference existing skills, workflows, and commands rather than inventing new approaches.
- Be honest about complexity. If a task is single-pass, don't dress it up as a pipeline. If it's a pipeline, don't pretend one session handles it.

---

## Before You Start: Memory Check

Query the Memory MCP for entities matching:
- `scope-to-spec-lesson-*` -- prior lessons from scope-to-spec runs
- The specific task type being scoped (e.g., `email-sequence`, `follow-up`, `research-dossier`)

If relevant lessons exist, factor them into your clarifying questions and spec defaults. Mention any relevant lessons to the user: "Last time we did [task type], we learned [lesson]. Factoring that in."

---

## Step 1: Scope

Take the user's rough idea and ask **3-5 clarifying questions** to nail down what this task actually is. Don't ask more than 5 -- that's interrogation, not scoping.

### What your questions must cover:

1. **Concrete deliverable** -- Not "do research" but "produce a 3-email follow-up sequence." What is the tangible output?
2. **Downstream consumer** -- Who uses this output? The user, a client, a downstream workflow? This determines quality bar and post-processing.
3. **Source material** -- What inputs already exist? Transcripts, research dossiers, product-marketing-context files, prior work? Get file paths where possible.
4. **Quality bar** -- Quick internal draft vs. client-facing polished deliverable? This drives the post-processing mode.
5. **Existing tools** -- Is there an existing workflow or skill that already does part of this? Prevents reinventing the wheel.

### After the user answers, propose 2-3 approaches:

For each approach, specify:
- **Which existing skills/workflows/commands** it would chain
- **Task type:** single-pass or pipeline
- **What the user would need to provide** (inputs not already in the workspace)
- **Tradeoffs** vs. the other approaches

Mark one as **Recommended** with a clear rationale. The user selects or modifies an approach. This feeds directly into the spec.

### Single-Pass vs. Pipeline Decision

Use this heuristic (from the files-as-shared-memory architecture):

**Single-pass** when:
- Source files are small enough to fit in one context window
- Expected output is contained (one document, one email, one analysis)
- One skill or workflow handles it end-to-end

**Pipeline** when:
- Multiple source files that collectively exceed comfortable context
- Output requires multiple intermediate steps (e.g., process transcript -> build persona -> draft emails)
- Different steps benefit from fresh context windows
- Multiple skills/workflows need to chain together

---

## Step 2: Spec

Write a structured spec to `_specs/[task-name].md` using the template below. Every field must be filled -- no blanks, no TBDs (except Open Questions, which exist precisely for unresolved items).

### The Spec Template

```markdown
# Spec: [Task Name]

**Created:** [YYYY-MM-DD]
**Status:** Draft

## Task Type
<!-- single-pass | pipeline -->

## Objective
<!-- One sentence: what does success look like when this is done? -->

## Inputs
<!-- Every source file or information source, with full paths -->
- [ ] `path/to/file.md` -- what it provides
- [ ] [Information from the user] -- what's needed and why

## Output
**Location:** `path/to/output-file.md`
**Format:** [Markdown doc | Email drafts | Slide content | Structured analysis | etc.]
**Naming convention:** [If part of a series or pattern]

## Success Criteria
<!-- 3-5 measurable or observable criteria. "Good" is not a criterion. -->
1. [Specific criterion]
2. [Specific criterion]
3. [Specific criterion]

## Scope Boundaries
**In scope:**
- [What this task covers]

**Out of scope:**
- [What this task explicitly does NOT cover]

## Skills and Tools
<!-- Which existing skills/workflows/commands will be used -->
- Skill: `[skill-name]` -- for [which part]
- Workflow: `[workflow-name]` -- for [which part]
- Command: `/user:[command-name]` -- for [which part]

## Post-Processing
<!-- none | copy-edit | brand-voice | critic | copy-edit + critic -->
**Mode:** [selected mode]
**Rationale:** [Why this mode]

## Quality Mode (Pipeline Tasks Only)
<!-- For each pipeline step: standard | critic-loop | diverge-converge -->
<!-- Leave blank for single-pass tasks -->

## Downstream Consumers
<!-- Who or what uses this output? -->
- [Person or process] -- uses it for [purpose]

## Open Questions
<!-- Anything unresolved that must be answered before execution -->
- [ ] [Question]
```

### Post-Processing Mode Reference

Choose based on who consumes the output:

| Mode | When to use | What it applies |
|------|-------------|-----------------|
| `none` | Internal/operational output | Nothing |
| `copy-edit` | Client-facing content | Copy-editing skill (seven sweeps) |
| `brand-voice` | Marketing/external content | Copy-editing + copywriting skills |
| `critic` | Analytical/strategic content | Critic-loop rubric |
| `copy-edit + critic` | Client-facing analytical content | Critic first, then copy-edit |

### After Writing the Spec

**Stop. Present the spec to the user. Explicitly ask:**

> "Review this spec. Anything to change before I plan the execution?"

Do NOT proceed until the user explicitly approves. If the user requests changes, update the spec and re-present. When approved, update the status from "Draft" to "Approved."

---

## Step 3: Plan (Appended to Spec)

Once the spec is approved, append an `## Execution Plan` section to the spec file.

### For single-pass tasks:

```markdown
## Execution Plan

1. Read input files: [list with paths]
2. Apply skill: `[skill-name]`
3. Write output to: `[output location from spec]`
4. Post-processing: [mode from spec] using [specific skill(s)]
```

### For pipeline tasks:

```markdown
## Execution Plan

### Phase 1: [Step Name]
- **Input:** [files]
- **Tool:** [skill/workflow/command]
- **Quality mode:** [standard | critic-loop | diverge-converge]
- **Output:** [intermediate file or final location]

### Phase 2: [Step Name]
- **Input:** [output from Phase 1 + any additional files]
- **Tool:** [skill/workflow/command]
- **Quality mode:** [standard | critic-loop | diverge-converge]
- **Output:** [intermediate file or final location]

### Phase N: Post-Processing
- **Mode:** [from spec]
- **Apply:** [specific skill(s)]
- **Output:** [final location from spec]

### Close-Out
- Update spec status to "Complete"
- Move spec to `_specs/completed/`
- Append to `task-log.md`
- Write Memory MCP lesson
- Clean up scaffolding files (`_pipeline-*`, `_critique.md`, etc.)
```

Present the plan and ask the user to confirm before execution.

---

## Step 4: Execute

### Single-pass tasks:
Execute directly in the current session -- read inputs, apply the skill, write the output, run post-processing. No dispatch mechanism needed.

### Pipeline tasks:
Operate as orchestrator following the pipeline command's architecture:
- Launch subagents via the Task tool
- Route information through files (files-as-shared-memory pattern)
- Sequence steps per the execution plan

**Technical constraint (honest):** Subagents cannot invoke slash commands. If the plan calls for `/user:critic-loop` on a step's output, run the critic-loop pattern directly -- launch critic subagent, launch revision subagent -- using the same logic already in the pipeline command.

### After execution completes:

Run the **Definition of Done** checklist:
1. Output file exists at the location declared in the spec
2. Post-processing has been applied per the spec
3. The user has reviewed and approved the output
4. Spec status updated to "Complete" and moved to `_specs/completed/`
5. `task-log.md` entry appended
6. Memory write-back executed (entity: `scope-to-spec-lesson-[task-type]-[date]`)
7. Scaffolding files cleaned up

Steps 4-7 happen together as a single close-out action.

### Memory Write-Back Entity Contents:
- Task type and whether single-pass or pipeline was the right call
- Which skills/tools were actually used vs. what was planned
- What post-processing caught (if anything)
- What the user changed during review

---

## File Path Conventions

**Spec files:** `_specs/[task-name].md`
**Completed specs:** `_specs/completed/[task-name].md`
**Output files:** Go wherever the output naturally belongs (NOT inside `_specs/`):
- Client follow-up emails -> relevant client/prospect folder
- Deliverable templates -> relevant role subdirectory
- Strategy docs -> relevant role folder

**Scaffolding files** (pipeline tasks only): Use existing `_pipeline-*` convention in the working directory.

---

## What This Skill Does NOT Do

- It is not a universal orchestrator. It is a structured way to go from rough idea to clear spec with optional planned execution.
- It does not replace brainstorming. The Scope step overlaps intentionally -- this is a pipeline entry point, not a brainstorming replacement.
- It does not claim automated dispatch between tools works seamlessly. It uses subagents reading files for execution and generates checklists for anything requiring the user to invoke a skill manually.
