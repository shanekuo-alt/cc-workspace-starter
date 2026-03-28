# Data Validation — Two-Step Research Verification

When a presentation contains data-driven claims — benchmarks, statistics, industry comparisons, performance metrics — those claims need sourcing. Unsourced numbers undermine credibility. This validation process catches inaccurate claims before they reach the audience.

## When to Offer

After the wireframe review, scan the approved wireframes for:
- Specific numbers compared to benchmarks ("2x the industry average")
- Industry statistics ("the average fashion brand sees X%")
- Performance claims ("efficient," "strong," "outperforming")
- Comparison language ("better than," "more than," "above average")

If 3+ data-driven claims are present, offer the validation step. Frame it as: "This presentation makes several data claims. Want me to run a quick validation to source them before we build?"

If the user declines, proceed without validation. If they accept, run the process below.

## The Two-Step Process

### Step 1: Identify and Search

Extract every verifiable claim from the wireframes. For each claim:

1. **State the claim exactly** as it appears in the presentation
2. **Assess load-bearing status** — would the narrative collapse if this claim is wrong? Load-bearing claims need the most rigorous sourcing.
3. **Search for external sources** — use 2-3 different search queries per claim to triangulate. Target:
   - Industry benchmark reports (WordStream, HubSpot, Databox, Statista)
   - Platform-published data (Meta, Google, LinkedIn own reports)
   - Major analytics platforms with real data (Triple Whale, Revealbot, AgencyAnalytics)
   - Reputable agency benchmark compilations (if above not available)

### Step 2: Structured Evaluation

For each claim, evaluate and document:

```markdown
### Claim N

**CLAIM:** [exact text from presentation]

**LOAD-BEARING BECAUSE:** [why this matters to the narrative]

**EVIDENTIARY STATUS:**
- Sources found: [with URLs — must be specific, not "industry data"]
- Source quality: Tier 1 (platform-own) / Tier 2 (major tools w/ real data) / Tier 3 (agency blogs) / Tier 4+ (unverifiable)
- Verdict: CONFIRMED / PARTIALLY-CONFIRMED / UNCONFIRMED / CONTRADICTED
- Confidence: HIGH / MEDIUM / LOW

**WHAT CHANGES IF THIS IS WRONG:** [impact on presentation narrative]

**RECOMMENDED ACTION:** KEEP / MODIFY / REMOVE
[If MODIFY: the corrected version with proper sourcing]
```

## Output

Save the verification to the same directory as the presentation:
`[presentation-name]-verification.md`

Include a summary table at the top:

```markdown
| Claim | Verdict | Confidence | Action |
|-------|---------|------------|--------|
| ...   | ...     | ...        | ...    |
```

And a Sources Index at the bottom with all URLs.

## Applying Results

After validation:
- **CONFIRMED claims:** Keep as-is, optionally add source attribution to the presentation
- **PARTIALLY-CONFIRMED claims:** Tighten the language to match what's actually defensible. Adjust benchmark ranges, multipliers, or comparison language.
- **UNCONFIRMED claims:** Remove the specific number or reframe as qualitative ("strong performance" instead of "3x the average")
- **CONTRADICTED claims:** Must be corrected or removed. Flag to the user immediately.

Update the wireframes with corrections before proceeding to HTML generation.

## Key Principles

- **Exact URLs required.** "According to industry data" is not acceptable. Every claim needs a traceable source.
- **Benchmark specificity matters.** "Fashion CTR on Meta" can range from 1.1% to 2.8% depending on campaign type, measurement period, and source. Specify which benchmark you're comparing against and why.
- **Err conservative.** If a claim is borderline defensible, tighten it. "Roughly double" is better than "2-3x" when the data is mixed. A slightly understated claim that holds up is worth more than a dramatic claim that crumbles.
- **Think adversarially.** What happens if the audience Googles this number? Will they find data that contradicts your claim? If so, fix it now.
