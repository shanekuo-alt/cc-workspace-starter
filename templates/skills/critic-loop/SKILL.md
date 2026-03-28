---
name: critic-loop
description: "Apply iterative critique passes to refine any output. Use when the user mentions 'critic loop', 'critique this', 'improve this output', 'review and revise', 'make this better through critique', or wants structured feedback and revision on existing work. Works on any content type: analytical, creative, strategic, or technical."
---

# Critic Loop

Apply a structured critic/reflection loop to improve the quality of existing output. This is a standalone component -- use it on any output, whether it came from a pipeline or from a regular session.

## How to Execute

### 1. Identify the Target

Determine what output needs critique:
- If a file path is provided in the arguments, use that
- If a description is provided, ask the user to specify the file or paste the content
- Read the target output fully before proceeding

### 2. Define the Rubric

Ask the user what evaluation criteria matter most, or infer from the content type:

**Analytical content:** Accuracy, completeness, logical consistency, evidence quality, counterarguments addressed, specificity of conclusions
**Creative content:** Originality, voice consistency, emotional resonance, specificity over generality, avoidance of cliches
**Strategic content:** Actionability, feasibility, prioritization logic, risk awareness, specificity of recommendations
**Technical content:** Correctness, clarity, completeness, edge cases, examples included

### 3. Launch Critic Agent

Launch a subagent (Task tool, subagent_type: general-purpose) with instructions to:
1. Read the target output file
2. Evaluate against the rubric above
3. Write critique to `_critique.md` in the working directory with this exact structure:

```
## Strengths
(What works well -- keep brief, 2-3 bullets)

## Gaps
(What's missing or incomplete -- be specific about what should be added)

## Weaknesses
(What's wrong, unclear, or could be significantly better -- cite specific passages)

## Specific Suggestions
(Concrete, actionable improvements -- not vague "make it better" but "rewrite paragraph 3 to include X because Y")
```

IMPORTANT: The critic must have a SKEPTICAL, ANALYTICAL posture. It is not trying to be nice. It is trying to find every way the output could be better.

### 4. Launch Revision Agent

Launch a NEW subagent (fresh context window) with instructions to:
1. Read the original output file
2. Read `_critique.md`
3. Rewrite the output addressing EVERY point in the critique
4. Write the revised output to the same file (overwrite) or a new file if the user prefers

### 5. Present Results

Show the user:
- 3-5 bullet summary of what the critic found
- The revised output
- Offer to run another iteration (max 2 total -- diminishing returns after that)

### 6. Cleanup

After the user approves the revision, delete `_critique.md`.
