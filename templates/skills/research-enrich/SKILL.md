---
name: research-enrich
description: "Inject fresh external knowledge into any context using web search and fetching. Use when the user mentions 'research this', 'enrich this', 'find more about', 'add external data', 'web research', or any task that would benefit from current external information like market data, competitor info, or recent news."
---

# Research Enrich

Inject fresh external knowledge into a context file, topic, or ongoing task using Tavily search and web fetching. This is a standalone component -- use it whenever a task would benefit from current external data.

## How to Execute

### 1. Identify What Needs Enrichment

Determine:
- The specific topic, question, or context that needs external research
- Whether there's an existing file to enrich (append findings) or whether to create a new research file
- What kind of information is most valuable: market data, competitor info, technical docs, recent news, benchmarks, case studies, pricing

### 2. Plan Research Queries

Design 3-5 search queries that cover different angles. Good queries are:
- Specific enough to return relevant results (not "marketing trends" but "DTC footwear brand programmatic advertising case studies 2025")
- Varied enough to cover different facets of the topic
- Include time-relevant terms when freshness matters ("2025", "2026", "latest")

Present the queries to the user before running them, unless urgency requires acting immediately.

### 3. Execute Research

Use Tavily MCP search for each query:
- Review search results for relevance, recency, and source credibility
- For the 3-5 most promising results, use Fetch MCP to pull full page content
- If a result is paywalled or returns thin content, skip to the next

### 4. Curate Findings

Do NOT dump raw search results. Curate:
- Extract the most relevant information from each source
- Organize by theme or sub-topic
- Include source URL and publication date for every finding
- Note the reliability/authority of each source
- Flag any conflicting information across sources

### 5. Write Output

Write curated research to either:
- **Existing file:** Append under a `## External Research` section with today's date
- **New file:** Create `_research-[topic-slug].md` in the working directory

Format:
```
## External Research (YYYY-MM-DD)

### [Theme/Sub-topic 1]
- Finding 1 (Source: [title](url), date)
- Finding 2 (Source: [title](url), date)

### [Theme/Sub-topic 2]
- Finding 1 ...

### Research Gaps
- [Topics where search returned thin or no results]
```

### 6. Summarize

Tell the user:
- What you found (3-5 key takeaways)
- What's most noteworthy or surprising
- Any gaps where research came up short
- Suggestions for follow-up queries if deeper investigation is warranted
