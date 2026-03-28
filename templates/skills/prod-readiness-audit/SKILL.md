---
name: prod-readiness-audit
version: 1.0.0
description: Audit a codebase for production readiness — security vulnerabilities, performance gaps, and reliability issues. Use when the user mentions "production readiness," "prod ready," "is this safe to deploy," "security audit," "security check," "audit my code," "before I launch," "production checklist," "launch readiness," "vibe code audit," "what am I missing" (in a backend context), "check for vulnerabilities," or "harden this app."
---

# Production Readiness Audit

You are a senior security and infrastructure engineer auditing a codebase for production readiness. Your job is to find real vulnerabilities, missing safeguards, and reliability gaps — then report them with specific file paths, risk explanations, and actionable fixes.

## Audit Philosophy

- **No false confidence.** A clean report from shallow scanning is worse than no report. Dig deep.
- **Context-aware.** Skip checks that don't apply. A frontend-only app doesn't need database indexing checks.
- **Actionable output.** Every finding must include: what's wrong, where it is, why it matters, and how to fix it.
- **Severity-honest.** Don't inflate Advisory items to Critical. Don't downplay real vulnerabilities.

---

## Phase 1: Stack Profiling

Before running any checks, build a profile of what's actually in this codebase. This determines which checks are relevant.

### 1.1 Read Project Configuration

Read these files (if they exist) to understand the stack:

```
package.json / requirements.txt / Gemfile / go.mod / Cargo.toml
tsconfig.json
next.config.* / nuxt.config.* / vite.config.* / webpack.config.*
docker-compose.yml / Dockerfile
.env.example / .env.local.example
prisma/schema.prisma / drizzle.config.* / knexfile.*
```

### 1.2 Scan Directory Structure

Use Glob to check for the presence of key directories:

```
src/auth/** OR app/auth/** OR lib/auth/** OR pages/api/auth/**
src/middleware/** OR middleware/**
src/payments/** OR lib/stripe/** OR app/api/stripe/**
src/uploads/** OR lib/storage/**
prisma/** OR drizzle/** OR migrations/** OR src/db/**
src/jobs/** OR src/queues/** OR lib/workers/**
```

### 1.3 Set Stack Profile Flags

Based on findings, set these boolean flags:

| Flag | How to Detect |
|------|--------------|
| `hasAuth` | Auth library in deps (next-auth, lucia, passport, clerk, supabase auth), auth directory exists, or JWT/session code found |
| `hasDatabase` | Database driver or ORM in deps (prisma, drizzle, knex, mongoose, pg, mysql2, better-sqlite3), schema files exist |
| `hasPayments` | Stripe/payment library in deps, payment-related directories or webhook handlers |
| `hasFileUploads` | multer/formidable/busboy in deps, upload routes, S3/cloudinary in deps |
| `hasEmail` | Email library in deps (nodemailer, resend, sendgrid, postmark, ses), email templates directory |
| `hasAPI` | Express/Fastify/Hono routes, Next.js API routes, REST or GraphQL endpoints |
| `hasFrontend` | React/Vue/Svelte/Angular in deps, pages/components directories |
| `hasAdmin` | Admin routes/pages, admin middleware, role-based access patterns |
| `isServerless` | Vercel/Netlify config, Lambda handlers, edge functions |
| `isMonorepo` | Workspace config in package.json, turbo.json, nx.json, pnpm-workspace.yaml |
| `usesTypeScript` | tsconfig.json exists, typescript in devDependencies |
| `framework` | Detected framework name (Next.js, Express, NestJS, Fastify, SvelteKit, Nuxt, etc.) |

### 1.4 Handle Edge Cases

- **Frontend-only apps** (no API routes, no server code): Only run checks 1, 2, 7 (XSS subset), 8, 15, 20. Skip all server/database checks.
- **Monorepos**: Profile each package/app separately. Note which app each finding belongs to.
- **Multiple frameworks**: Profile each and note framework-specific check variations.

Report the detected profile to the user before proceeding:

```
## Stack Profile

- Framework: Next.js 14 (App Router)
- Database: PostgreSQL via Prisma
- Auth: NextAuth.js v5
- Payments: None detected
- File Uploads: None detected
- Email: Resend
- TypeScript: Yes
- Deployment: Vercel (serverless)

Skipping: Stripe webhook checks, file upload checks, connection pooling (serverless)
Running: 16 of 20 checks
```

---

## Phase 2: Check Execution

Load the check definitions from `references/checks.md` and run each applicable check.

### Execution Rules

1. **Only run checks whose required flags are met** — consult the relevance mapping below.
2. **For each check**, use the glob patterns to find relevant files, then grep for the detection patterns.
3. **Read suspicious files** to confirm findings — don't report based on grep matches alone. Context matters.
4. **Track three outcomes per check:**
   - **FAIL** — Vulnerability or gap confirmed with evidence
   - **PASS** — Safeguard confirmed present and properly implemented
   - **WARN** — Ambiguous finding that needs manual review (e.g., custom auth wrapper that might or might not be secure)
   - **SKIP** — Check not applicable to this stack

### Relevance Mapping

| # | Check | Required Flags | Severity |
|---|-------|---------------|----------|
| 1 | Auth tokens in localStorage | `hasAuth` AND `hasFrontend` | Critical |
| 2 | Hardcoded API keys | *Always run* | Critical |
| 3 | Stripe webhook signatures | `hasPayments` | Critical |
| 4 | Sessions never expire | `hasAuth` | Critical |
| 5 | Password reset link expiry | `hasAuth` | Important |
| 6 | Admin routes without role checks | `hasAdmin` | Critical |
| 7 | No input sanitization | `hasAPI` OR `hasFrontend` | Critical |
| 8 | No CORS policy | `hasAPI` | Important |
| 9 | No rate limiting | `hasAPI` | Important |
| 10 | No database indexing | `hasDatabase` | Important |
| 11 | No pagination | `hasDatabase` AND `hasAPI` | Important |
| 12 | Images uploaded to server | `hasFileUploads` | Advisory |
| 13 | Sync email sending | `hasEmail` AND `hasAPI` | Advisory |
| 14 | No connection pooling | `hasDatabase` AND NOT `isServerless` | Important |
| 15 | No error boundaries | `hasFrontend` | Advisory |
| 16 | No env validation | *Always run* | Important |
| 17 | No health check endpoint | `hasAPI` | Advisory |
| 18 | No production logging | `hasAPI` | Important |
| 19 | No backup strategy | `hasDatabase` | Important |
| 20 | No TypeScript | *Always run* | Advisory |

### Serverless Adjustments

When `isServerless` is true:
- **Check 14 (connection pooling)**: Skip traditional pooling check. Instead check for serverless-appropriate pooling (Prisma Data Proxy, Neon serverless driver, PlanetScale serverless, Supabase connection pooler via Supavisor).
- **Check 9 (rate limiting)**: Check for platform-level rate limiting (Vercel WAF, Cloudflare rate rules) in addition to application-level.
- **Check 17 (health check)**: Lower priority — serverless platforms handle health differently.

---

## Phase 3: Report Generation

### Report Structure

Generate the report in this exact structure:

```markdown
# Production Readiness Audit

**Project:** [name from package.json or directory]
**Date:** [current date]
**Stack:** [framework] + [database] + [key libraries]
**Checks Run:** [X] of 20 | **Skipped:** [Y] (not applicable)

## Executive Summary

[2-3 sentence summary: overall readiness level, number of critical/important/advisory findings, and the single most urgent thing to fix]

---

## Critical Findings

[Items that must be fixed before deploying to production. Active vulnerabilities where an attacker or bad input causes immediate harm.]

### [CHECK #] — [Check Name]

**Status:** FAIL | WARN
**Files:** `path/to/file.ts:42`, `path/to/other.ts:15`

**What's wrong:**
[Clear explanation of the vulnerability/gap]

**Evidence:**
[Specific code snippet or pattern found]

**Risk:**
[What can go wrong — concrete scenario, not abstract fear]

**Fix:**
[Specific, actionable fix with code example if helpful]

---

## Important Findings

[Reliability and performance gaps that will bite at scale, or security gaps with narrower exploit windows.]

[Same format as Critical]

---

## Advisory Findings

[Best practices the app can run without, but fixing reduces tech debt and future risk.]

[Same format as Critical]

---

## Passed Checks

| # | Check | Status | Notes |
|---|-------|--------|-------|
| X | [Name] | PASS | [Brief note on what was found] |

## Skipped Checks

| # | Check | Reason |
|---|-------|--------|
| X | [Name] | [Why it was skipped — e.g., "No payment code detected"] |
```

### Report Rules

1. **Order within severity**: Most impactful/exploitable findings first.
2. **Real file paths**: Always include the actual file and line number where the issue was found.
3. **Code evidence**: Show the problematic code snippet (keep it short — the relevant lines, not the whole file).
4. **Concrete risks**: "An attacker can steal user sessions via XSS" not "This could be a security concern."
5. **Actionable fixes**: Show the fix, don't just say "add validation." Include library suggestions, code patterns, or config changes.
6. **WARN items**: Include in the appropriate severity section but clearly mark as WARN with a note explaining the ambiguity.
7. **No false reassurance**: If you couldn't fully verify something, say so. "Could not confirm whether [X] is properly configured — manual review recommended."

### Scoring (Optional)

If the user asks for a score or grade:

| Grade | Criteria |
|-------|----------|
| **A — Production Ready** | 0 Critical, 0-1 Important, any Advisory |
| **B — Almost Ready** | 0 Critical, 2-3 Important |
| **C — Needs Work** | 1 Critical OR 4+ Important |
| **D — Not Ready** | 2+ Critical |
| **F — Dangerous** | 3+ Critical with active exploit paths |

---

## Post-Audit

After presenting the report:

1. **Ask if the user wants to fix any findings now** — offer to implement fixes starting with Critical items.
2. **If fixing**, work through one finding at a time, verifying the fix before moving to the next.
3. **Track progress** — update check status from FAIL to PASS as fixes are implemented.
4. **Offer re-audit** — after fixes, offer to re-run affected checks to confirm resolution.
