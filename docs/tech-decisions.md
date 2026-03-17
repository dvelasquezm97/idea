# Technical Decisions & Cost Notes

## Stack
- **Frontend**: Vite + React + TypeScript + Tailwind CSS
- **Testing**: Vitest + Playwright
- **UI Components**: shadcn/ui

## AI Model Selection Strategy
Always evaluate per task:
| Task Type | Candidates | Notes |
|-----------|-----------|-------|
| Simple classification | Haiku / Gemini Flash / GPT-4o-mini | Cheapest, fast |
| Complex reasoning | Sonnet / Gemini Pro / GPT-4o | Mid-tier |
| Critical decisions | Opus / Gemini Ultra / GPT-4 | Most expensive, highest accuracy |

## Data Access
- **Current**: BigQuery (direct queries)
- **Future**: REST API
- **Strategy**: Build a data access layer with an abstraction so we can swap BigQuery → REST API without rewriting the analysis engine

## Tools & MCP Servers
See [Tools & Skills](tools-and-skills.md) for the full list of MCP servers, skills, and when each is used.

## Server Stack (Stage 1.4)
- **Backend**: Express + TypeScript (ESM), run with `tsx`
- **AI SDK**: `@anthropic-ai/sdk` (Claude API with tool-calling)
- **Data**: `@google-cloud/bigquery` (25 parameterized queries)
- **Scripts**: `npm run server` / `npm run server:dev` (hot reload)

## Multi-Agent Fraud Team (BUILT)
- **Three-tier escalation**: Junior Analyst (Haiku) → Senior Analyst (Sonnet + tools) → Head of Fraud (Sonnet, review only)
- **Phase 1** (always run): 6 core BQ queries → Haiku triage
- **Phase 2** (on-demand): 19 BQ queries as Claude tools for Senior Analyst
- **Head of Fraud**: Reviews ban/freeze actions, can downgrade only
- **Orchestrator**: Deterministic TypeScript routing, no AI for orchestration
- **Cost**: ~$0.005 clear users, ~$0.04 suspicious, ~$0.07 full escalation
- **Full architecture**: `docs/fraud-agent-architecture.md`

## Server File Structure
```
server/
  index.ts              — Express server + API routes
  config.ts             — Model names, thresholds, env vars
  types.ts              — All TypeScript interfaces
  bigquery.ts           — 25 BQ query functions
  tool-definitions.ts   — 19 Claude tools for Senior Analyst
  orchestrator.ts       — Escalation chain router
  decision-log.ts       — In-memory decision log
  agents/
    base-agent.ts       — Core tool-calling loop
    fraud-analyst.ts    — Junior (Haiku, Phase 1 only)
    senior-fraud-analyst.ts — Senior (Sonnet, Phase 2 tools)
    head-of-fraud.ts    — Supervisor (Sonnet, review only)
  prompts/
    fraud-analyst.md    — Triage rules
    senior-fraud-analyst.md — Investigation + quality guardrails
    head-of-fraud.md    — False-positive protection
```

## Architecture Notes
- Claude Code = main builder
- May use Gemini for specific tasks (cost comparison pending)
- Keep it simple and operational
