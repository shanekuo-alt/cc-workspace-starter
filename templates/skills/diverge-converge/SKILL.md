---
name: diverge-converge
description: "Run multiple agents in parallel with genuinely different perspectives, then synthesize the best elements. Use when the user mentions 'diverge converge', 'multiple perspectives', 'explore different angles', 'brainstorm from multiple viewpoints', or wants breadth of analysis on any task."
---

# Diverge-Converge

Run multiple agents in parallel with genuinely different perspectives on the same task, then synthesize the best elements into a unified output. This is a standalone component -- use it on any task where breadth of perspective matters.

## How to Execute

### 1. Identify Task and Context

Determine:
- What needs to be analyzed, created, or explored
- What source files or context to provide (ask the user if not clear)
- Whether the task is analytical, creative, or strategic (this determines the perspectives)

### 2. Design the Perspectives

Choose 2-3 genuinely different lenses. Each must produce MEANINGFULLY DIFFERENT output -- not just rephrased versions of the same analysis.

**Analytical tasks:**
- Perspective A: Opportunity-focused -- What's the upside? What's possible?
- Perspective B: Risk-focused -- What could go wrong? What's being overlooked?
- Perspective C: Comparative -- How does this relate to broader patterns, benchmarks, or precedents?

**Strategic tasks:**
- Perspective A: Customer/user lens -- What does the audience need, feel, fear?
- Perspective B: Competitive lens -- How does this position against alternatives? What's the market context?
- Perspective C: Operational lens -- Is this feasible? What are the resource and timeline implications?

**Creative tasks:**
- Perspective A: Bold/unconventional -- Push boundaries, break expectations
- Perspective B: Proven/familiar -- Use established patterns that reliably work
- Perspective C: Hybrid -- Combine unexpected elements from different approaches

Ask the user which perspectives to use if the task doesn't clearly fit one category, or if they have specific lenses in mind.

### 3. Launch Parallel Agents

Launch 2-3 subagents IN PARALLEL (multiple Task tool calls in a single message). Each:
1. Reads the same context/source files
2. Has a clearly stated perspective framing in its prompt (tell it explicitly: "You are analyzing this from a [perspective] lens. Your job is to surface insights that would be invisible from other angles.")
3. Writes to a separate file:
   - `_diverge-a.md` (Perspective A)
   - `_diverge-b.md` (Perspective B)
   - `_diverge-c.md` (Perspective C, if using 3)

### 4. Launch Synthesis Agent

After ALL parallel agents complete, launch ONE synthesis subagent that:
1. Reads ALL diverge output files
2. Follows this synthesis process:
   - **Agreements:** Identify where perspectives align (high confidence points)
   - **Contradictions:** Identify where they disagree and resolve with reasoning
   - **Unique insights:** Capture insights from each perspective that the others missed entirely
   - **Unified output:** Produce a single output that is stronger than any individual perspective
3. Writes the synthesized output to the location the user specifies (or `_converged-output.md` by default)

### 5. Present Results

Show the user the synthesized output. Briefly note (2-3 sentences) which perspectives contributed the most distinctive insights.

### 6. Cleanup

After the user approves, offer to delete `_diverge-a/b/c.md` files.

## Notes

- Always use at least 2 perspectives. Maximum 3 -- more adds noise, not signal.
- The synthesis step is the most important. Give it a detailed, specific prompt.
- If one perspective produces clearly weaker output, the synthesis agent should weight it down, not force equal representation.
