# Fraud Guardian Console - Project Plan

## Stage 1: Fraud Detection Team (MVP) — IN PROGRESS

### Objective
Build a three-tier fraud detection team: Junior Analyst (triage) → Senior Analyst (deep investigation) → Head of Fraud (supervisor review). Input: User ID. Output: Fraud verdict + recommended action.

**MVP is recommend-only** — no action execution (API for actions will come in Stage 2).

### Sub-stages

#### 1.1 - Define Fraud Rules & Signals — DONE
- All fraud patterns documented in `docs/fraud-detection.md`
- 10 signal types with strength levels (weak/medium/strong)
- Earning speed benchmarks, risky offers, geo patterns

#### 1.2 - Data Layer Setup — DONE
- BigQuery connected (service account + 25 queries)
- All queries documented in `docs/bigquery-reference.md`
- 24 working, 1 blocked (Q7 — duplicates table not in BQ)
- Test script: `scripts/test-queries.mjs`

#### 1.3 - Multi-Agent Architecture — DONE (documented)
- Three-tier escalation: Junior (Haiku) → Senior (Sonnet) → Head of Fraud (Sonnet)
- Two-phase BQ approach: Phase 1 (6 core queries) + Phase 2 (19 on-demand tools)
- Full architecture in `docs/fraud-agent-architecture.md`

#### 1.4 - Build Server & Agents — DONE
- Express backend (`server/` directory) with `npm run server` / `server:dev`
- BigQuery data layer: 25 query functions + Phase 1 parallel fetch
- Base agent with tool-calling loop (handles Claude API + tool execution)
- Junior Fraud Analyst (Haiku, Phase 1 triage, no tools)
- Senior Fraud Analyst (Sonnet, 19 Phase 2 BQ tools)
- Head of Fraud (Sonnet, review only, no tools)
- Orchestrator: deterministic escalation routing
- Decision log (in-memory for MVP)
- API: `POST /api/analyze/:userId`, `GET /api/decisions`, `GET /api/health`
- Tested: fraudulent user → full 3-tier escalation ($0.07), clear user → Haiku only ($0.005)

#### 1.5 - Console UI (MVP) — TODO
- Connect existing Lovable sketch to real API
- Input: Enter User ID
- Output: Triage result, specialist verdict (if escalated), supervisor review (if applicable)
- Display cost and queries run

#### 1.6 - Testing & Validation — TODO
- Test with known fraudulent users
- Test with known good users
- Validate triage accuracy (most legit users should get "clear")
- Validate escalation chain works correctly

### Key Decisions
- Data: BigQuery now → REST API later (abstraction layer)
- Actions: Recommend-only for MVP → API execution in Stage 2
- UI: Lovable sketch is starting point, can fully reshape
- Models: Haiku for triage, Sonnet for deep analysis and review

---

## Stage 2: Specialist Operators

### Objective
Add domain-specific agents that all consult the Fraud Team first before making their own decisions.

### Agents
- **Withdrawal Approver** — Evaluate withdrawal requests (block/approve/escalate)
- **Banning Operator** — Ban/unban decisions
- **KYC/ID Operator** — Verification decisions
- **Support Operator** — Support request handling

### Key Design
- All specialists call the Fraud Team first (fraud-first consultation)
- Fraud verdict is passed as context to each specialist
- Head of Fraud reviews negative actions
- Caching: reuse recent fraud verdicts for the same user

### API Routes
```
POST /api/withdrawal/:userId  → Fraud Team → Withdrawal Approver → HoF
POST /api/ban-review/:userId  → Fraud Team → Banning Operator → HoF
POST /api/kyc-review/:userId  → Fraud Team → KYC Operator → HoF
POST /api/support/:userId     → Fraud Team → Support Operator
```

---

## Stage 3: QA & Continuous Improvement

### Objective
Active middle management that audits past decisions and improves agent prompts over time.

### Agents
- **User Quality Lead** — Reviews fraud/ban/KYC decisions for false positives
- **Support Lead** — Reviews withdrawal/support decisions for errors

### How It Works
1. Collect recent decisions from decision log
2. Cross-reference with outcomes (appeals, later fraud discovery, good user friction)
3. Analyze patterns in errors
4. Propose prompt improvements for employee agents
5. Head of Fraud approves changes before applying

### Pending from User
- "Good user" definition — needed for QA leads to identify false positives
- Unbanning criteria — needed for banning operator

### API Routes
```
POST /api/qa/run              → Trigger QA review cycle
GET  /api/qa/reports          → List past QA reports
POST /api/qa/apply/:id        → Apply approved prompt changes
```

---

## Future Stages (TBD)
- Automated batch processing (run fraud analysis on all pending withdrawals)
- Action execution via Freecash REST API
- Executive dashboard (CFO view — withdrawals, fraud caught, geo risk, bans)
- User quality scoring system
- Geo risk analysis

## Status: Stage 1 IN PROGRESS (2026-03-11)
