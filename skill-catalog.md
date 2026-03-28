# Skill Catalog

Skills extend what Claude Code can do. Each one teaches Claude a specific workflow, technique, or domain expertise. Browse by tier, add what fits your work.

---

## How Skills Work

- **Custom skills** live in `~/.claude/skills/[name]/SKILL.md`. Claude reads them when triggered.
- **Plugins** are installed via `claude mcp add --plugin [url]`. They bundle multiple skills.
- **Workflows** live in your workspace's `workflows/` folder. Triggered by saying the trigger phrase.
- **MCP servers** add external tool access (web search, browser automation, etc.).

---

## MANDATORY (core to effective Claude Code usage)

These are pre-checked during setup. You can uncheck any, but we strongly recommend all five.

### skill-creator
Build and test your own skills. The meta-skill: create, evaluate, and iterate on new skills with structured test cases and benchmarking.
- **Type:** Custom skill
- **Install:** Copy to `~/.claude/skills/skill-creator/`
- **Invoke:** `/skill-creator` or describe what skill you want to build

### export
Copy Claude's output to clipboard as clean plain text. Bypasses terminal formatting issues.
- **Type:** Custom skill
- **Install:** Copy to `~/.claude/skills/export/`
- **Invoke:** `/export`, "copy that", "grab what you said"

### dump
Route unstructured thoughts (voice-to-text, quick notes) into the right files in your workspace.
- **Type:** Custom skill
- **Install:** Copy to `~/.claude/skills/dump/`
- **Invoke:** `/dump` or "process my brain dump"

### critic-loop
Apply iterative critique passes to refine any output. Launches a critic agent then a revision agent.
- **Type:** Custom skill
- **Install:** Copy to `~/.claude/skills/critic-loop/`
- **Invoke:** `/critic-loop [file]` or "critique this output"

### context7
Auto-fetch current library documentation when you reference third-party libraries. Ensures Claude uses up-to-date APIs.
- **Type:** Plugin (MCP)
- **Install:** `claude mcp add context7 -- npx -y @upstash/context7-mcp@latest`
- **Invoke:** Automatic when you mention libraries by name
- **Requires:** Node.js installed

---

## HIGHLY RECOMMENDED

### frontend-slides
Create stunning, animation-rich HTML presentations from scratch or by converting PowerPoint files. Zero dependencies, single HTML file output.
- **Type:** Custom skill (with references/)
- **Install:** Copy to `~/.claude/skills/frontend-slides/`
- **Invoke:** "Create a presentation about [topic]" or `/frontend-slides`
- **Note:** Includes brand intelligence scraping and data validation sub-workflows

### diverge-converge
Run multiple agents in parallel with genuinely different perspectives, then synthesize the best elements into a unified output.
- **Type:** Custom skill
- **Install:** Copy to `~/.claude/skills/diverge-converge/`
- **Invoke:** `/diverge-converge [task]` or "analyze this from multiple angles"

### pipeline
Orchestrate multi-step workflows using files as shared memory between subagents. Supports critic loops, parallel perspectives, and fresh context windows at each step.
- **Type:** Custom skill
- **Install:** Copy to `~/.claude/skills/pipeline/`
- **Invoke:** `/pipeline [task]` or "run this as a pipeline"

### research-enrich
Inject fresh external knowledge into any context using web search and fetching. Curated, not raw dumps.
- **Type:** Custom skill
- **Install:** Copy to `~/.claude/skills/research-enrich/`
- **Invoke:** `/research-enrich [topic]` or "research this topic"
- **Requires:** Tavily MCP server for web search

---

## RECOMMENDED FOR YOUR ROLE

### write-spec
Scope tasks before execution. Forces clarity on inputs, outputs, success criteria, and tooling before any work begins.
- **Type:** Custom skill
- **Install:** Copy to `~/.claude/skills/write-spec/`
- **Invoke:** `/write-spec` or "spec this out"
- **Best for:** Technical roles, project managers, developers

### prod-readiness-audit
Audit a codebase for security vulnerabilities, performance gaps, and reliability issues. 20-check framework with severity grading.
- **Type:** Custom skill
- **Install:** Copy to `~/.claude/skills/prod-readiness-audit/`
- **Invoke:** `/prod-readiness-audit` or "is this safe to deploy?"
- **Best for:** Developers shipping production code

### client
Load client/prospect context from organized folders. Pulls in persona, research, recent activity, and related tasks.
- **Type:** Custom skill
- **Install:** Copy to `~/.claude/skills/client/`
- **Invoke:** `/client [name]` or "pull up [client name]"
- **Best for:** Account executives, account managers, partner-facing roles

---

## SITUATIONAL (install if it matches your work)

### Superpowers Plugin (12 skills)
Developer workflow tools: planning, debugging, parallel agents, TDD, code review, and more.
- **Type:** Plugin
- **Install:** `claude mcp add superpowers -- npx -y claude-code-superpowers`
- **Best for:** Developers, engineers, technical roles
- **Note:** Installs as one plugin with all 12 skills

### Sales Plugin (9 skills)
Account research, call prep, call summary, outreach drafting, competitive intelligence, forecasting, pipeline review, daily briefing, and asset creation.
- **Type:** Plugin
- **Install:** `claude mcp add sales -- npx -y claude-code-sales`
- **Best for:** AEs, BDRs, sales leaders, account managers
- **Note:** Installs as one plugin with all 9 skills

### Marketing Plugin (6 skills)
Brand voice, campaign planning, competitive analysis, content creation, email sequences, performance analytics, and SEO audit.
- **Type:** Plugin
- **Install:** `claude mcp add marketing -- npx -y claude-code-marketing`
- **Best for:** Marketing managers, content creators, growth roles
- **Note:** Installs as one plugin with all 6 skills

### Frontend Design Plugin
Create production-grade UI components and pages with high design quality. Fights generic "AI slop" aesthetics.
- **Type:** Plugin
- **Install:** `claude mcp add frontend-design -- npx -y claude-code-frontend-design`
- **Best for:** Designers and frontend developers building interfaces

### Research Dossier Workflow
4-type research dossier generator: prospect intake, call prep, campaign analysis, design research. Deep web research with source citation.
- **Type:** Workflow
- **Install:** Copy to `[workspace]/workflows/research-dossier.md`
- **Invoke:** "research dossier on [topic]"
- **Best for:** Strategists, researchers, AEs doing deep prospect research
- **Warning:** Token-intensive. Each dossier uses significant context.

---

## MCP SERVERS (recommended infrastructure)

### Playwright
Browser automation. Required by some skills (frontend-slides brand intelligence, data validation).
- **Install:** `claude mcp add playwright -- npx -y @anthropic-ai/mcp-playwright`
- **Requires:** Node.js

### Tavily
Web search and research engine. Powers research-enrich and research dossier workflows.
- **Install:** `claude mcp add tavily -- npx -y tavily-mcp@latest`
- **Requires:** Tavily API key (free tier available at tavily.com)

### Sequential Thinking
Multi-step structured reasoning for complex problems. Helps Claude break down problems methodically.
- **Install:** `claude mcp add sequential-thinking -- npx -y @anthropic-ai/mcp-sequential-thinking`
