---
name: pipeline
description: "Orchestrate multi-step workflows using files as shared memory between subagents. Use when the user mentions 'pipeline', 'multi-step workflow', 'orchestrate this', or has a complex task that benefits from fresh context windows, critic loops, and parallel perspectives chained together."
---

# Pipeline -- Files as Shared Memory Orchestrator

You are now operating as a pipeline orchestrator using the Files as Shared Memory architecture. Your job is to coordinate subagents through a multi-phase pipeline that maximizes output quality through fresh context windows, critic loops, and parallel perspectives.

**You are the ORCHESTRATOR.** You do NOT read source files directly. You do NOT do the generative work yourself. You launch subagents and tell them which files to read and write. You only read the final output file at the end for synthesis.

## Step-by-Step Execution

### 1. Parse the Task

Identify:
- What is the task? (analysis, creative work, research, strategy, etc.)
- What are the input/source files? (ask the user if not specified)
- Where should the final output go? (ask the user if not specified)
- What quality level is needed? (default: critic loop on the most important step)

### 2. Memory Check

Query the Memory MCP for lessons from prior pipeline runs:
- Search for entities related to "pipeline-lessons" and the specific task type
- If relevant lessons exist, incorporate them into your subagent prompts below

If no memories exist yet, skip this step -- memories will be created at the end of this run.

### 3. Phase 1a -- Context Consolidation

Launch ONE subagent (Task tool, subagent_type: general-purpose) with instructions to:
1. Read ALL source files listed in the task
2. Write a single consolidated file: `_pipeline-context.md` in the working directory
3. The consolidation must be PURPOSE-CURATED -- tell the subagent what the downstream workers will do with this context, so it knows what to preserve and what to omit
4. Preserve emotional/behavioral detail, narrative texture, and the "why" behind data points -- not just dry facts

The subagent's prompt should specify:
- Full paths of every source file to read
- What the downstream task is (so it curates appropriately)
- Output path: `_pipeline-context.md`
- That this is a consolidation for downstream workers, not a summary for a human

### 4. Phase 1b -- Research Enrichment (If Applicable)

**Use this phase when** the task would benefit from external knowledge: competitive intel, market data, current documentation, recent news, industry benchmarks.

**Skip this phase when** the task is purely internal: refactoring content, synthesizing existing docs, creative work from established context.

If using, launch ONE subagent with instructions to:
1. Read `_pipeline-context.md` to understand what context already exists
2. Design 3-5 targeted search queries
3. Use Tavily search to find relevant external information
4. Use Fetch to pull full content from the 2-3 most relevant URLs
5. Curate findings (not raw dumps) and append to `_pipeline-context.md` under a `## External Research` section
6. Include source URLs for attribution

### 5. Phase 2 -- Work Steps

Break the generative work into sequential steps. For each step, choose a quality mode:

**STANDARD** -- Use for straightforward, mechanical steps.
Launch ONE subagent that:
1. Reads `_pipeline-context.md` (fresh, full-fidelity)
2. Reads `_pipeline-output.md` from prior steps (skip for Step 1)
3. Does its work
4. Appends output to `_pipeline-output.md`

**CRITIC LOOP** -- Use when accuracy or completeness is critical.
First, launch a WORKER subagent (same as Standard). Then launch a CRITIC subagent that:
1. Reads the worker's output section from `_pipeline-output.md`
2. Evaluates against these criteria: completeness, accuracy, logical consistency, actionability, specificity
3. Writes critique to `_pipeline-critique.md` with structure: Strengths, Gaps, Weaknesses, Specific Suggestions
Then launch a REVISION subagent that:
1. Reads the original context, the output, AND the critique
2. Rewrites the section incorporating all critique points
3. Updates the section in `_pipeline-output.md`
Maximum 2 critique-revision cycles.

**DIVERGE-CONVERGE** -- Use when breadth of perspective matters.
Launch 2-3 subagents IN PARALLEL (multiple Task calls in one message), each with:
- The same context files
- A DIFFERENT perspective or analytical framework:
  - For analytical: Optimistic vs. Risk-focused vs. Comparative
  - For strategic: Customer vs. Competitive vs. Operational
  - For creative: Bold vs. Proven vs. Hybrid
- Each writes to a separate file: `_pipeline-diverge-a.md`, `_pipeline-diverge-b.md`, `_pipeline-diverge-c.md`
Then launch a SYNTHESIS subagent that reads all diverge outputs and writes a unified version to `_pipeline-output.md`.

**DIVERGE-CONVERGE + CRITIC** -- Maximum quality. Use for the single most important step.
Run Diverge-Converge, then run Critic Loop on the synthesized output.

**Mode selection guide:**
- Default to Standard unless there's a reason not to
- Use Critic Loop on the step that is the "core insight" of the pipeline
- Use Diverge-Converge when the step requires multiple viewpoints
- Use DC + Critic only for the single highest-stakes output

### 6. Phase 3 -- Synthesis

NOW read `_pipeline-output.md` yourself. This is the one time the orchestrator reads content directly. Your context at this point is lean -- just the original task, short subagent prompts, and the output file. This gives you maximum context capacity for the highest-judgment work.

Synthesize the output:
- Evaluate quality and coherence
- Assemble the final deliverable
- Present to the user for review

### 7. Phase 4 -- Memory Write-Back

After the pipeline completes, write lessons learned to the Memory MCP:
- Create or update an entity: "pipeline-lesson-[task-type]-[date]"
- Record: task type, quality modes used, what the critic caught, what worked well, what to improve

### 8. Cleanup Offer

After the user approves the final output, offer to delete scaffolding files:
- `_pipeline-context.md`
- `_pipeline-output.md`
- `_pipeline-critique.md` (if exists)
- `_pipeline-diverge-*.md` (if exist)

## Naming Convention

All scaffolding files:
- Prefixed with `_pipeline-`
- Placed in the current working directory
- Treated as temporary -- deleted after final approval

## Important Rules

- Keep subagent prompts SHORT. The rich context lives in the files, not in your prompts.
- Run steps SEQUENTIALLY by default. Only run in parallel for diverge-converge or genuinely independent steps.
- Each subagent prompt must specify: which files to read, what to do, where to write, what format.
- Never pass large content through your own context -- route it through files.
