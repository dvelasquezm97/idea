# Tools, Skills & MCP Servers

Overview of external tools, Claude Code commands, skills, hooks, and MCP servers we use (or plan to use) in this project, and when each one is needed.

---

## Custom Slash Commands (`.claude/commands/`)

Commands sourced from [anthropics/claude-code plugins](https://github.com/anthropics/claude-code/tree/main/plugins) and adapted for local use. Each `.md` file becomes a `/command`.

### /feature-dev — Structured Feature Development

**Agents used:** `code-explorer`, `code-architect`, `code-reviewer` (skills in `.claude/skills/`)

Guided 7-phase workflow: Discovery → Codebase Exploration → Clarifying Questions → Architecture Design → Implementation → Quality Review → Summary.

**When to use:**
- Building any Stage 1 feature (fraud engine, console UI, data layer)
- Any new feature that touches multiple files or needs architectural decisions
- Complex integrations where requirements are unclear

**When NOT to use:** Single-line bug fixes, trivial changes, urgent hotfixes

**Example:**
```
/feature-dev Build the fraud analysis engine with rule-based scoring
/feature-dev Add CFO analytics dashboard page
```

---

### /code-review — Automated PR Review

Multi-agent PR review with confidence-based scoring (threshold: 80/100) to filter false positives. Uses 4 parallel agents: 2x CLAUDE.md compliance, 1x bug detection, 1x git history analysis.

**When to use:**
- Before merging any PR — especially fraud logic, scoring rules, and financial calculations
- Run locally first (`/code-review`), then post to PR (`/code-review --comment`)

**When NOT to use:** Draft PRs, trivial automated PRs, urgent hotfixes

**Example:**
```
/code-review              # Review locally (output to terminal)
/code-review --comment    # Post review as GitHub PR comment
```

**Requires:** `gh` CLI installed and authenticated

---

### /hookify — Custom Hook Creator

**Related commands:** `/hookify-list`, `/hookify-configure`, `/hookify-help`

Creates custom hooks from plain English — no need to edit config files manually.

**When to use:**
- Enforce project conventions (e.g., "never use `any` type in TypeScript")
- Block dangerous operations (e.g., "don't modify .env.production directly")
- Require certain behaviors (e.g., "always run tests before stopping")
- After noticing Claude doing something unwanted — run `/hookify` to auto-detect and prevent it

**Example:**
```
/hookify Never hardcode BigQuery credentials in source files
/hookify Warn when editing fraud scoring thresholds without a comment explaining why
/hookify-list             # See all active rules
/hookify-configure        # Enable/disable rules interactively
```

Rules are saved as `.claude/hookify.*.local.md` files and take effect immediately.

---

### /commit, /commit-push-pr, /clean-gone — Git Workflow

| Command | What it does |
|---------|-------------|
| `/commit` | Stage + commit with auto-generated message matching repo style |
| `/commit-push-pr` | Commit + push + create GitHub PR in one step |
| `/clean-gone` | Delete local branches already removed from remote |

**When to use:**
- `/commit` — after completing a piece of work, for quick commits during dev
- `/commit-push-pr` — when feature is done and ready for review
- `/clean-gone` — periodic cleanup after merging PRs

**Requires:** `gh` CLI for `/commit-push-pr`

---

## Hooks (`.claude/settings.json` + `.claude/hooks/`)

### security-guidance — Security Pattern Detection

**Hook:** PreToolUse (runs automatically on every Edit/Write/MultiEdit)
**Script:** `.claude/hooks/security_reminder_hook.py`

Monitors 9 security patterns in real-time when editing files:
1. GitHub Actions command injection
2. `child_process.exec` injection
3. `new Function()` code injection
4. `eval()` code execution
5. `dangerouslySetInnerHTML` XSS
6. `document.write` XSS
7. `.innerHTML` XSS
8. `pickle` deserialization attacks
9. `os.system` injection

**When it activates:** Automatically — no command needed. Shows a warning and blocks the edit (once per file per session).

**Why critical for this project:** We handle sensitive fraud/financial data. Prevents accidental security vulnerabilities.

**Disable (if needed):** Set env var `ENABLE_SECURITY_REMINDER=0`

### hookify hooks — Custom Rule Engine

**Scripts:** `.claude/hooks/hookify/` (PreToolUse, PostToolUse, Stop, UserPromptSubmit)

Evaluates rules from `.claude/hookify.*.local.md` files on every tool use. Created via the `/hookify` command.

#### Active Hookify Rules

| Rule | File | Event | Action | What it catches |
|------|------|-------|--------|-----------------|
| **review-before-commit** | `hookify.review-before-commit.local.md` | bash | warn | Forces a code review of staged changes before every `git commit` |
| **block-env-commits** | `hookify.block-env-commits.local.md` | bash | **block** | Prevents staging `.env` files (secrets must never be committed) |
| **block-injection-patterns** | `hookify.block-injection-patterns.local.md` | file | warn | Catches unsafe code execution and XSS-prone patterns |
| **block-hardcoded-secrets** | `hookify.block-hardcoded-secrets.local.md` | file | warn | Catches hardcoded passwords, API keys, tokens, or secrets in code |
| **block-sql-injection** | `hookify.block-sql-injection.local.md` | file | warn | Catches SQL queries built with string concatenation (use parameterized queries) |
| **block-logging-secrets** | `hookify.block-logging-secrets.local.md` | file | warn | Catches console logging of variables named token, password, secret, etc. |
| **block-wildcard-cors** | `hookify.block-wildcard-cors.local.md` | file | warn | Catches wildcard or overly permissive CORS configurations |
| **block-disabled-auth** | `hookify.block-disabled-auth.local.md` | file | warn | Catches commented-out authentication/authorization checks |

**Manage rules:** `/hookify-list` to view, `/hookify-configure` to enable/disable.

---

## Commands & Hooks by Stage (Quick Reference)

| Stage | Commands & Hooks Used |
|-------|----------------------|
| **All stages** | security-guidance (auto hook), `/commit`, `/hookify` |
| **1.2 Data Layer** | `/feature-dev` |
| **1.3 Fraud Engine** | `/feature-dev`, `/code-review` |
| **1.4 Console UI** | `/feature-dev`, `/code-review`, frontend-design (auto skill) |
| **1.5 Testing** | `/code-review` |
| **2+ Automation** | `/feature-dev`, `/code-review` |

---

## Installed Skills (`.claude/skills/`)

### frontend-design
- **File**: `.claude/skills/frontend-design.md`
- **What**: Production-grade UI design guidance. Emphasizes bold aesthetic direction, distinctive typography, purposeful motion, and avoiding generic AI aesthetics.
- **When to use**: Stage 1.4 (Console UI) and every UI change after. Invoke when building new pages, components, or redesigning existing views.
- **How to use**: Reference this skill when creating UI components. It guides design thinking before implementation — choose an aesthetic direction, select distinctive fonts, define color palette, then build.

### code-explorer, code-architect, code-reviewer
- **Files**: `.claude/skills/code-explorer.md`, `.claude/skills/code-architect.md`, `.claude/skills/code-reviewer.md`
- **What**: Specialized agent skills used by `/feature-dev`. code-explorer traces features through the codebase, code-architect designs implementation blueprints, code-reviewer checks for bugs and quality issues with confidence scoring.
- **When to use**: Automatically invoked by `/feature-dev`. Can also be invoked manually (e.g., "Launch code-explorer to trace how authentication works").

### hookify-rules
- **File**: `.claude/skills/hookify-rules/SKILL.md`
- **What**: Guide for writing hookify rule files (`.claude/hookify.*.local.md`). Covers YAML frontmatter syntax, event types, pattern matching, conditions, and operators.
- **When to use**: When creating hookify rules manually or when `/hookify` needs guidance on rule syntax.

### webapp-testing
- **File**: `.claude/skills/webapp-testing.md`
- **Scripts**: `.claude/skills/webapp-testing/scripts/with_server.py` — manages server lifecycle during tests
- **Examples**: `.claude/skills/webapp-testing/examples/` — element discovery, console logging, static HTML automation
- **What**: Python/Playwright toolkit for automated browser testing. Follows a "reconnaissance-then-action" pattern: wait for load, screenshot, find selectors, then test.
- **When to use**: Stage 1.5 (Testing & Validation) and ongoing regression testing. Use after any UI change to verify nothing is broken.
- **How to use**: Write Python scripts using Playwright's sync API. Use `with_server.py` to manage dev server lifecycle. Always wait for `networkidle` before inspecting dynamic content. Run scripts with `--help` first before reading source.

### mcp-builder
- **File**: `.claude/skills/mcp-builder.md`
- **Reference docs**: `.claude/skills/reference/` — MCP best practices, TypeScript guide, Python guide, evaluation guide
- **What**: Comprehensive guide for building MCP servers. Covers 4 phases: research & planning, implementation, review & testing, evaluation.
- **When to use**:
  - Stage 1.2 — if we build a custom BigQuery MCP connector
  - Stage 2+ — building the Freecash REST API connector (required)
- **How to use**: Follow the 4-phase workflow. Recommended stack is TypeScript with streamable HTTP. Use reference docs for language-specific patterns. Create 10 evaluation questions after building to validate quality.

### skill-creator
- **File**: `.claude/skills/skill-creator.md`
- **What**: Guide for creating, testing, and iterating on custom Claude skills. Covers intent capture, draft writing, parallel testing, evaluation, and optimization.
- **When to use**: Stage 2+ when we create custom skills (e.g., a `fraud-analysis` skill that encodes our fraud detection logic for reuse across conversations).
- **How to use**: Follow the workflow: define intent, write draft SKILL.md, create test cases, run parallel evaluations (with/without skill), review results, iterate until satisfied.

### Pre-installed (via mcpservers.org)

| Skill | What it does | When we use it |
|-------|-------------|----------------|
| **react-best-practices** | React/Next.js performance patterns from Vercel | Stage 1.4 — building the console UI, and every UI change after |
| **supabase-postgres** | Postgres query optimization & best practices | If we add a local DB for caching, audit logs, or agent memory |
| **playwright** | Browser automation for testing | Stage 1.5 — end-to-end UI testing, and ongoing regression tests |
| **claude-api** | Build apps using the Anthropic SDK | Stage 1.3 — fraud analysis engine if we use Claude as the reasoning model |

---

## MCP Servers to Install

### Stage 1.2 — Data Layer Setup

| MCP / Tool | Purpose | Priority |
|-----------|---------|----------|
| **BigQuery MCP** (`@ergut/mcp-bigquery-server`) | Read-only BigQuery access. Query user data by ID across `core.users`, `core.user_tasks`, `freecash.*` tables. Config: needs GCP project ID + service account key. | **Required** |

### Stage 1.5 — Testing & Validation

| MCP / Tool | Purpose | Priority |
|-----------|---------|----------|
| **Sentry** | Error tracking & performance monitoring. Catch failures in fraud analysis runs, track false positives/negatives. | **Recommended** — install before going live |

### Stage 2+ — Operations & Automation

| MCP / Tool | Purpose | Priority |
|-----------|---------|----------|
| **Google Workspace** | Broader Google Cloud integration (Sheets for reports, Gmail for alerts, etc.) | Nice to have |
| **Zapier** | Workflow automation — Slack alerts when high-risk fraud is detected, daily summary emails to CFO | Nice to have |
| **Freecash REST API connector (custom)** | Replace BigQuery with direct API calls for actions (ban, approve, KYC request). Built using MCP Builder skill. | **Required** for Stage 2 |

---

## Tools We Build Ourselves

| Tool | Stage | Description |
|------|-------|-------------|
| **BigQuery data layer** | 1.2 | Abstraction over BigQuery with swap-to-REST-API design. Uses `@google-cloud/bigquery` SDK directly. |
| **Fraud analysis engine** | 1.3 | Rule-based + AI reasoning engine. Model TBD (evaluate Haiku/Flash/4o-mini for cost). |
| **Freecash API connector** | 2+ | MCP server wrapping Freecash REST API for action execution (ban, approve withdrawal, request KYC). |

---

## AI Model Usage Plan

See [Tech Decisions](tech-decisions.md) for the full model selection strategy. Summary of where models are used:

| Task | Stage | Likely Model | Cost Tier |
|------|-------|-------------|-----------|
| Bogus email detection | 1.3 | Rule-based (no AI) | Free |
| Fraud signal aggregation | 1.3 | Rule-based (no AI) | Free |
| Complex fraud reasoning | 1.3 | Haiku / Gemini Flash | Low |
| Borderline case analysis | 1.3 | Sonnet / Gemini Pro | Medium |
| Account takeover detection | 2+ | Sonnet / GPT-4o | Medium |

> **Cost reminder**: Always warn before enabling any AI model call. We evaluate Anthropic vs Gemini vs OpenAI for each task.

---

## Skills by Stage (Quick Reference)

| Stage | Skills Used |
|-------|------------|
| **1.2 Data Layer** | mcp-builder (if custom BQ connector), BigQuery MCP |
| **1.3 Fraud Engine** | claude-api |
| **1.4 Console UI** | frontend-design, react-best-practices |
| **1.5 Testing** | webapp-testing, playwright |
| **2+ Automation** | mcp-builder, skill-creator, Sentry, Zapier |
