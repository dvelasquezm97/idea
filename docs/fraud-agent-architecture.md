# Fraud Operations Agent Team — Architecture

How the AI-powered fraud operations team works, from input to verdict.

> **Cardinal rule**: NEVER ban or cause friction to a legitimate user. Every architectural decision serves this principle.

## Related Documents
- [Fraud Detection Rules](fraud-detection.md) — Signal definitions and strength levels
- [BigQuery Reference](bigquery-reference.md) — All 40 queries with SQL and return schemas
- [Withdrawal Approval](withdrawal-approval.md) — Withdrawal-specific fraud process
- [Banning & Unbanning](banning-unbanning.md) — Action criteria
- [ID/KYC Verification](id-kyc-verification.md) — Verification process

---

## Team Structure

```
                         ┌───────────────────────┐
                         │    Head of Fraud      │  Sonnet — Full tools, review + verify
                         │    (Supervisor)       │  Can downgrade, never upgrade
                         └───────────┬───────────┘
                                     │
              ┌──────────────────────┼──────────────────────┐
              │                      │                      │
    ┌─────────┴──────────┐  ┌───────┴────────┐    ┌────────┴────────┐
    │ User Quality Lead  │  │  Monitoring    │    │  Support Lead   │
    │ (QA — reports to   │  │  Lead (St.1.5) │    │  (QA — St.3)    │
    │  Head of Fraud)    │  └───────┬────────┘    └─────────────────┘
    │                    │    ┌─────┴──────┐        Audits past
    │ • Batch QA every   │    │            │        decisions
    │   5 Junior clears  │  Earn       Financial
    │ • Weekly audit of  │  Mon        Monitor
    │   all decisions    │
    └────────────────────┘
┌────────────────────────────────────────────┐
│          Fraud Team (Stage 1)              │
│                                            │  ┌───────────────┐
│  ┌──────────────────────────────────────┐  │  │ Specialist    │
│  │ Senior Fraud Analyst (Sonnet)        │  │  │ Operators     │
│  │ Deep investigation, 19 BQ tools      │  │  │ (Stage 2)     │
│  │ Verdict + signals + action           │  │  │               │
│  └──────────────────┬───────────────────┘  │  │ - Withdrawal  │
│                     │                      │  │ - Ban/Unban   │
│  ┌──────────────────┴───────────────────┐  │  │ - KYC/ID      │
│  │ Junior Fraud Analyst (Haiku)         │  │  │ - Support     │
│  │ Fast triage on Phase 1 data          │  │  └───────────────┘
│  │ clear / suspicious / obvious_fraud   │  │    All consult
│  └──────────────────┬───────────────────┘  │    Fraud Team first
│                     │                      │
└─────────────────────┼──────────────────────┘
                      │
                "clear" (async, non-blocking)
                      │
          ┌───────────┴────────────┐
          │ User Quality Lead      │  Sonnet — Async QA
          │ (batch review)         │  Every 5 clears + weekly audit
          │ Reports to Head of     │  Non-blocking (pipeline returns
          │ Fraud                  │  immediately to user)
          └────────────────────────┘
```

**Escalation flow**: User ID → Junior triages → if suspicious, Senior investigates → if ban/freeze/low confidence, Head of Fraud reviews (can only downgrade). If Junior says "clear", result returns immediately but the User Quality Lead asynchronously batch-reviews every 5 clears for false negatives.

**User Quality Lead** reports to the Head of Fraud. It handles both real-time batch QA (every 5 clears) and periodic broader audits (weekly review of all decision types). Findings are surfaced to the Head of Fraud for action.

### Agent Roles

| Agent | Stage | Type | Purpose |
|-------|-------|------|---------|
| Fraud Analyst (Junior) | 1 | Real-time | Fast triage on Phase 1 data — clear/suspicious/obvious_fraud |
| Senior Fraud Analyst | 1 | Real-time | Deep investigation with Phase 2 tools when Junior flags something |
| Head of Fraud | 1 | Real-time | Reviews all negative actions, **verifies with tools**, can only downgrade |
| User Quality Lead | 1 | Async QA | Reports to Head of Fraud. Batch-reviews Junior "clear" decisions (every 5) + weekly audit of all decisions. Catches false negatives, suggests prompt improvements |
| Earning & Behavior Monitor | 1.5 | Scheduled | Proactive: high earners, offer abuse, skipped tasks, dormant accounts, fraud rings |
| Financial Monitor | 1.5 | Scheduled | Proactive: purchase patterns, chargebacks, excessive withdrawals, shared banned addresses, account takeover (Q29-Q33, Q39, Q40) |
| Monitoring Lead | 1.5 | Scheduled | TypeScript coordinator: dedup, prioritize, flag users for human-initiated investigation |
| Withdrawal Approver | 2 | Real-time | Evaluates withdrawal requests (consults fraud team first) |
| Banning Operator | 2 | Real-time | Ban/unban decisions (consults fraud team first) |
| KYC/ID Operator | 2 | Real-time | Verification decisions (consults fraud team first) |
| Support Operator | 2 | Real-time | Support request handling (consults fraud team first) |
| Support Lead | 3 | Periodic QA | Reviews withdrawal/support decisions, improves agent prompts |

---

## Fraud Detection Team (Stage 1) — Three-Tier Escalation

```
User ID
  │
  ▼
┌──────────────────────┐
│   Fraud Analyst      │  Haiku — Phase 1 only (7 queries)
│   (Junior Triage)    │  Quick triage: clear / suspicious / obvious_fraud
└──────────┬───────────┘
           │
     "clear" → DONE (~$0.005) → async: User Quality Lead (every 5 clears)
           │
     "suspicious" or "obvious_fraud"
           ▼
┌──────────────────────┐
│  Senior Fraud        │  Sonnet — Phase 2 tools (19 queries on-demand)
│  Analyst             │  Deep investigation, full verdict + signals
└──────────┬───────────┘
           │
     "no_action" / "flag_for_review" → DONE (~$0.04)
           │
     "ban" / "freeze" or confidence < 0.80
           ▼
┌──────────────────────┐
│   Head of Fraud      │  Sonnet — Full tools, review + verify
│   (Supervisor)       │  Can downgrade, never upgrade
└──────────────────────┘
           │
     Final decision → DONE (~$0.06-0.08)
```

### Fraud Analyst (Junior) — Triage

**Model**: claude-haiku-4-5 (fast, cheap)
**Data**: Phase 1 only — Q1, Q6, Q10, Q15, Q18, Q21, Q25
**No tools** — receives Phase 1 data as context, returns triage decision

**Triage output**:
```json
{
  "triage": "clear | suspicious | obvious_fraud",
  "confidence": 0.95,
  "reasoning": "New account, 3 days old, $0.40 earned, no flags, US IP, no restrictions.",
  "suspiciousSignals": []
}
```

**Triage rules**:
- `clear`: No red flags. Account looks normal.
- `suspicious`: Some signals present (risky country, flags, restrictions, high earnings for age, etc.)
- `obvious_fraud`: Already banned, extreme chargeback rate, or clear fraud pattern in Phase 1 alone.

**Key guardrails**:
- Q6 risk flags are **hints only** — cannot classify as suspicious based solely on flags
- VPN awareness: one-time VPN usage alone is not suspicious; VPN + other signals (bogus email, high earnings, new account) = suspicious
- Underage users (under 16) must always be flagged
- High-level users (level 500+, $200+ purchases) get more benefit of the doubt
- Currency: all values in points, divide by 1,000 for USD

### Senior Fraud Analyst — Deep Investigation

**Model**: claude-sonnet-4-6 (complex reasoning + tool use)
**Data**: Receives Phase 1 data + Junior's triage assessment
**Tools**: All 19 Phase 2 BQ queries as Claude tools

**Guardrails in prompt**:
- Multiple strong signals required before recommending ban — no single signal justifies it
- Consider legitimate explanations: shared household IPs, VPN for privacy, developing-country users genuinely earning
- Confidence below 80% → recommend flag_for_review instead of ban/freeze
- Ignore userip duplicates from 2026-02-04 to 2026-02-19
- Must independently verify Q6 risk flags using actual data tools (Q17, Q14, Q16, Q24) — never cite flags as evidence without verification

**Account Takeover (ATO) detection** — active wave (2026-03):
- Triple signal: new device (new resolution) + new IP (different /16 subnet) + new Stake/Crypto withdrawal address
- All three present → strong ATO → recommend freeze or ban
- Two of three → recommend flag_for_review at minimum
- IP subnet comparison: `176.0.44.18` and `176.0.130.138` share `/16` (same network, not suspicious). `176.0.x.x` → `85.132.x.x` = different network (suspicious)
- "Peek" behavior: new device/IP appearing 1-2 days before withdrawal attempt

**VPN/Proxy classification** (when detected):
- **One-time VPN**: Sporadic usage → lower risk, recommend `flag_for_review` (warning + ID check path)
- **Multi-time VPN**: Consistent VPN logins → high risk, likely geo-spoofing
- **Proxy user**: 2+ countries same day via local ISPs → high risk, deliberate spoofing
- **High-level user exception**: Level 500+ AND $200+ IAP → extra consideration before ban

**Unban appeal context**: When reviewing previously banned users, reads profile notes first, cross-references with actual data, and considers whether ban was correct. See [Banning & Unbanning](banning-unbanning.md).

**Error detection**: Reviews the Junior's triage for mistakes (currency confusion, signal overweight, etc.) and includes `promptFeedback` in JSON when errors are found. See [Self-Improving Feedback Loop](#self-improving-feedback-loop-stage-14c).

### Head of Fraud — Supervisor

**Model**: claude-sonnet-4-6 (review quality matters)
**Tools**: All 19 Phase 2 BQ queries (same as Senior) — used surgically to resolve doubts
**Primary job**: Catch false positives — protect legitimate users from over-enforcement

#### Tools Usage

The Head of Fraud has access to all 19 BQ query tools (same as the Senior Analyst). However, the Head should use tools **surgically** — not re-run the entire investigation, but verify specific doubts:

- If the Senior's evidence chain has a gap, query the missing data directly
- If a signal seems unreliable (e.g., relying on Q6 flags), verify with the actual data source
- If purchase/earning amounts don't add up, check Q10/Q9 directly
- **Do not** re-run all queries the Senior already ran — trust their data unless something looks wrong

**Fires when**:

| Source Agent | Triggers Review | Skips Review |
|-------------|----------------|-------------|
| Senior Fraud Analyst | ban, freeze, or confidence < 0.80 | no_action, flag_for_review with confidence >= 0.80 |
| Withdrawal Approver (St.2) | block, or escalate with amount >= $100 | approve |
| Banning Operator (St.2) | Always (bans are high-impact) | — |
| KYC Operator (St.2) | request_id_verification (causes friction) | no_action |
| Support Operator (St.2) | Never (low-stakes) | — |

#### Action Hierarchy & Downgrade Rules

The Head can **only downgrade** actions (less severe), never upgrade:

```
ban → freeze → flag_for_review → no_action
       ↑ most severe                least severe ↑
```

| Action | Meaning |
|--------|---------|
| `ban` | Permanent account ban — reversible only via unban appeal |
| `freeze` | Temporary restriction — pending investigation or ID verification |
| `flag_for_review` | No automated action — sent to human fraud team |
| `no_action` | User appears legitimate — no restrictions |

| Senior Recommends | Head Can Downgrade To | When |
|-------------------|----------------------|------|
| `ban` | `freeze` | Strong signals but mitigating factors (verified, purchases, first offense) |
| `ban` | `flag_for_review` | Medium-strength signals or legitimate explanations possible |
| `ban` | `no_action` | Evidence is weak, circumstantial, or based on unreliable data |
| `freeze` | `flag_for_review` | Signals don't justify account restriction |
| `freeze` | `no_action` | Evidence is clearly insufficient |

#### VPN/Proxy Action Guidelines

| VPN Category | Recommended Path | Downgrade Rule |
|-------------|-----------------|----------------|
| One-time VPN | Warning + ID check | Always downgrade ban → freeze or flag_for_review |
| Multi-time VPN (high-level: lvl 500+, $200+ IAP) | Extra scrutiny | Downgrade if only recent VPN usage |
| Multi-time VPN (low-level) | Ban appropriate | Only downgrade if other mitigating factors |
| Proxy user | Ban appropriate | Only downgrade if other mitigating factors |

#### Unban Appeal Review

When reviewing previously banned users:
- Ban clearly incorrect (data error, weak signals) → approve unban
- Ban correct but profile now compliant → recommend ID verification path
- Fraud confirmed → maintain ban
- Underage (under 16) → must remain banned per ToS
- Account takeover claims → freeze + escalate to management

#### Review Checklist

1. **Signal quality**: Multiple strong signals? Corroborated by different data sources? Were Q6 risk flags relied upon without independent verification?
2. **False positive patterns**: Shared household IPs, VPN for privacy, developing country users, new-but-active accounts, past restrictions lifted
3. **Evidence strength**: Circumstantial vs definitive? Proportionate to action? If evidence seems incomplete, **verify directly with tools** before approving a negative action.
4. **User impact**: In-app purchases (higher bar), verified (higher bar), first offense (consider freeze over ban)
5. **Protected Heavy Buyer**: If user has $200+ verified purchases and zero chargebacks, max action is `freeze` (never `ban`) unless ATO exception applies. See [Protected Heavy Buyer](#protected-heavy-buyer).

See [Fraud Detection — Action Hierarchy](fraud-detection.md#action-hierarchy--downgrade-rules) and [VPN Handling](vpn-handling.md) for full details.

---

## CRITICAL: Currency & Units

All monetary values in the database are in **Freecash points**, NOT USD.
- **1,000 points = $1 USD** (divide by 1000 to convert)
- This applies to: `user_balance`, `total_withdrawn`, `total_user_purchases`, `coins`, `amount`, all revenue fields
- All agent prompts include this conversion rule
- Agents must always report amounts in USD

## Protected Heavy Buyer

Heavy buyers (whales) are the most valuable users on the platform. The system must **never auto-ban** a verified heavy buyer — if their account is compromised, freezing protects their money while preserving the relationship.

### Definition

A user qualifies as a **Protected Heavy Buyer** when:
- **$200+ in verified in-app purchases** (from Q10 `user_in_app_actions`, not the stale Q1 aggregate)
- **Zero chargebacks** (Q15 returns empty or all chargebacks resolved)

### Protection Rules

| Rule | Detail |
|------|--------|
| **Max automated action** | `freeze` — never `ban` |
| **Enforcement** | Applied deterministically in the orchestrator (TypeScript), not just prompt guidance |
| **Scope** | Applies to all pipeline exits: Senior recommendation, Head of Fraud review, monitoring dispatch |

### ATO Exception — Protection Suspended

Account takeover (ATO) can make a legitimate whale account look fraudulent. When ATO is detected, the protection **is suspended** — but `freeze` is still the correct action (protects the buyer's money from the attacker).

**Triple signal (all three must be present)**:
1. **New device**: new resolution/fingerprint not seen before on this account (Q14)
2. **New IP subnet**: different `/16` subnet from historical IPs (Q16/Q24)
3. **New withdrawal address**: withdrawal to a crypto/payment address never used before (Q12/Q39)

All three present → ATO likely → protection suspended → `freeze` (still not `ban`, because freeze protects the buyer's money)

### Location Exception — Protection Suspended

Rapid location changes suggest account compromise or geo-spoofing:
- **3+ country/location changes in 7 days** (from Q24 activity log + Q17 IP metadata)
- One location change while traveling is normal
- Three or more in a week is suspicious → protection suspended

### Why Not Just Ban?

- A legitimate whale who gets banned may never come back — lost lifetime revenue
- If the account is actually compromised (ATO), a freeze protects the buyer's money from the attacker
- If the account is NOT compromised (false positive), the user's experience is preserved
- Human review can always escalate a freeze to a ban after investigation

---

## Phase 1 — Core Snapshot (Always Run)

| Query | Name | Why it's in Phase 1 |
|-------|------|---------------------|
| Q1 | General User Information | Account age, email, country, balance, earnings — the foundation |
| Q6 | Risk Flags | Quick check for system-detected risk flags (**low weight — hints only, not evidence**) |
| Q10 | In-App Purchases | Individual purchase transactions from `user_in_app_actions` — **reliable purchase data** (overrides stale Q1 aggregate). Detects purchase velocity, concentration, and campaign fraud. |
| Q15 | Chargebacks | Direct fraud signal — high chargeback rates or patterns |
| Q18 | Restrictions History | Past bans/freezes with reasons — enforcement history |
| Q21 | Signup Data | Signup IP, country, campaign — baseline to compare against current behavior |
| Q25 | Last Known IP | Current IP for quick geo/VPN check |

> **Why Q10 is in Phase 1**: The `total_user_purchases` aggregate in Q1 (`core.users`) can be stale or incomplete. Q10 queries `user_in_app_actions` directly and shows individual purchase records with amounts in local currency — this is the same source the monitoring team uses. Without Q10, the Junior can miss extreme purchase patterns (e.g., 104 purchases worth $1,560 in 8 days that Q1 shows as "$1.43").

## Phase 2 — On-Demand Deep Dives (Senior Analyst Tools)

| Query | Name | Senior calls this when... |
|-------|------|--------------------------|
| Q2 | Ban History | User has `is_banned = true` or restrictions show past bans |
| Q3 | Freeze History | Restrictions show past freezes |
| Q4 | ID Verification | Wants to check verification status |
| Q5 | KYC Verification | Wants to check KYC status |
| Q7 | Duplicate Accounts | **BLOCKED** — not available in BigQuery |
| Q8 | User Offers | Suspicious earning speed or offer completion patterns |
| Q9 | User Payout | Needs full earnings breakdown over time |
| Q10 | In-App Purchases | **Now in Phase 1** — still available as Phase 2 tool for Senior's direct use |
| Q11 | Deposit History | Checking deposit patterns |
| Q12 | Withdrawals | Reviewing withdrawal history, types, amounts |
| Q13 | Support Tickets | Checking for unusual support patterns |
| Q14 | Device Information | Suspicious device/fingerprint, account takeover signals |
| Q16 | User IP History | Multiple IPs, geo changes, new IP patterns |
| Q17 | IP Metadata | VPN/proxy/Tor detection, fraud scores |
| Q19 | Lifted Restrictions | Why past bans/freezes were reversed |
| Q20 | Internal Notes | Past moderator observations |
| Q22 | Auth Profiles | Login method changes (account takeover signal) |
| Q23 | User Offer Tasks | Task completion timing — impossible speeds |
| Q24 | Activity Log | Login patterns, IP changes over time |

### Example reasoning

```
Phase 1 shows:
  - Account is 5 days old
  - Already earned $15 with 0 purchases
  - Signup from Bangladesh, last IP in USA
  - No restrictions yet

Junior Analyst: "suspicious" (confidence 0.55) — geo mismatch, high earnings for age

Senior Analyst calls:
  → Q17 (IP Metadata) — VPN detected, fraud_score: 85
  → Q8 (User Offers) — Dice Dreams, 3 tasks in 2 days
  → Q23 (User Offer Tasks) — impossible completion timing
  → Q14 (Device Info) — timezone Asia/Dhaka, resolution 360x800

Senior verdict: FRAUDULENT (confidence 0.94)
Signals: New account + impossible earning speed + VPN + geo spoofing + risky offer
Recommended action: Ban

Head of Fraud reviews → Approved. Multiple strong signals, no false-positive patterns.
Final decision: Ban
```

---

## Proactive Monitoring Team (Stage 1.5)

The monitoring team runs **on a schedule** (not per-user triggers), scanning BigQuery for suspicious patterns across all users and feeding flagged users into the existing fraud team pipeline.

```
Cron triggers cycle (every 2-6 hours depending on monitor)
  │
  ▼
Run aggregate BQ queries (Q26-Q40)
  │ Returns: lists of users exceeding thresholds
  ▼
┌──────────────┐  ┌──────────────────┐
│ Earning &    │  │ Financial        │
│ Behavior     │  │ Monitor          │
│ Monitor      │  │ (Haiku)          │
│ (Haiku)      │  │                  │
│ Q26-Q28,     │  │ Q29-Q33,Q39,Q40  │
│ Q34-Q38      │  │ (7 queries,      │
│              │  │  1 AI call)       │
└──────┬───────┘  └──────┬───────────┘
       └─────────────────┘
                  ▼
       ┌──────────────────┐
       │ Monitoring Lead  │  TypeScript (deterministic)
       │ - Deduplicate    │  NOT an AI agent
       │ - Merge severity │
       │ - Apply rules    │
       │ - Build batch    │
       └────────┬─────────┘
                ▼
    ┌───────────────────────┐
    │ alert users → Fraud   │  Each user goes through
    │ Team (Junior→Sr→HoF) │  normal investigation pipeline
    │                       │  with monitoring context
    │ watch users → Queue   │  Escalate after 2 cycles
    └───────────────────────┘
```

### Monitor Coverage

| Monitor | Queries | AI Calls | Detects |
|---------|---------|----------|---------|
| Earning & Behavior | Q26-Q28, Q34-Q38 | 1x Haiku | High earners above baseline, offer anomalies, impossible speeds, fraud rings (shared addresses/IPs/devices), skipped tasks, dormant account activation |
| Financial | Q29-Q33, Q39, Q40 | 1x Haiku | Purchase frequency, high-value purchases, chargebacks, excessive withdrawals, shared addresses with banned users, new account withdrawals, new withdrawal addresses, **cross-correlation** (cashback abuse: chargeback + shared withdrawal address, purchase velocity + withdrawal timing) |

> **Why merge Purchase + Withdrawal?** Analyzing purchases and withdrawals together in a single AI call enables cross-correlation that separate monitors cannot detect. For example: a user with chargebacks (Q40) sharing a withdrawal address with banned users (Q32) is a much stronger signal when seen together than in isolation. One fewer AI call per cycle also reduces cost.

### Protected Heavy Buyer in Monitoring

When the Financial Monitor flags a user with **$200+ purchases and zero chargebacks**, the Monitoring Lead caps severity at `watch` (never `alert`). This prevents auto-dispatch of protected heavy buyers into the investigation pipeline. Human operator can still manually investigate.

### Severity Levels

| Severity | Criteria | Action |
|----------|----------|--------|
| `alert` | Shared address with banned user, 5x+ baseline earnings with $0 purchases, fraud ring (3+ users), multiple skipped tasks + high earnings | Flagged for investigation (user selects from UI) |
| `watch` | 3-5x baseline earnings, high purchase frequency, dormant account activation, new withdrawal address, **protected heavy buyer flagged by any monitor** | Queue; escalates to alert after 2 consecutive watch cycles |

### Scheduling

| Monitor | Frequency |
|---------|-----------|
| Earning & Behavior | Every 6 hours |
| Ring Detection | Every 12 hours |
| Financial | Every 2 hours |

### Integration with Fraud Pipeline

Monitoring does **not** auto-dispatch users to the fraud pipeline. Instead, flagged users appear in the Monitoring UI where the human operator reviews them and clicks "Investigate" to trigger a live streaming investigation (`/investigate/:userId`). This gives the operator control over which users are investigated and avoids long background processing queues.

When a user is investigated (manually from the UI), the full fraud pipeline runs: Junior → Senior → Head of Fraud, with real-time streaming results.

---

## Cross-Agent Consultation — Fraud-First (Stage 2)

All Stage 2 agents must consult the Fraud Team before making their own decision.

```
Withdrawal request for user 12345
  │
  ▼
┌──────────────────────────────────┐
│  Step 1: Fraud Team Assessment   │  Reuses Junior → Senior pipeline
│  (automatic, cached if recent)   │  Returns: verdict + signals + confidence
└──────────────┬───────────────────┘
               │
               ▼
┌──────────────────────────────────┐
│  Step 2: Specialist Decision     │  Receives fraud verdict as context
│  (domain-specific analysis)      │  + its own domain-specific data
└──────────────┬───────────────────┘
               │
               ▼
┌──────────────────────────────────┐
│  Step 3: Head of Fraud Review    │  If negative action recommended
│  (conditional)                   │
└──────────────────────────────────┘
```

**Caching**: If a fraud analysis was run for the same user within the last N minutes, reuse it instead of re-running. Avoids duplicate BQ queries and AI calls.

**Example — Withdrawal Approver receives**:
```
FRAUD ASSESSMENT:
- Verdict: suspicious (confidence: 0.72)
- Signals: VPN detected, risky country flag, account 12 days old
- Recommended action: flag_for_review

YOUR TASK: Evaluate this withdrawal request ($50 to Stake address)
given the fraud assessment above plus the withdrawal-specific data below...
```

The specialist can agree with, override, or add nuance to the fraud verdict based on its domain expertise.

---

## Self-Improving Feedback Loop (Stage 1.4c)

Agents detect errors in each other's work and suggest prompt corrections for human approval.

**Flow**: Senior detects Junior error → includes `promptFeedback` in JSON → Head of Fraud validates (or auto-forward if Head not invoked) → `prompt_change_request` SSE event → violet PromptFeedbackCard in UI → human approves/dismisses → prompt file backed up + correction appended → next investigation uses updated prompt.

**Feedback categories**: `currency_confusion`, `signal_overweight`, `signal_underweight`, `missing_context`, `logic_error`, `other`

**Risk flag de-prioritization**: Q6 system flags are low-weight hints. Junior cannot classify as suspicious based solely on flags. Senior must verify independently with tools (Q17, Q14, Q16, Q24). Head flags when evidence relies on Q6 without verification.

**Safety**: Backup before modify, append-only corrections, size validation (>50% growth rejected), human approval required, dynamic prompt loading (re-reads from disk each analysis).

**API**: `GET /api/prompt-changes`, `POST .../approve`, `POST .../dismiss`, `GET .../history`

**Files**: `server/prompt-manager.ts`, `src/components/investigation/PromptFeedbackCard.tsx`, `src/pages/PromptChanges.tsx`

**UI access**: Prompt feedback cards appear inline during live investigations. All pending and historical changes are also available on the dedicated Prompt Changes page (`/prompt-changes`) in the sidebar.

---

## User Quality Lead — QA Agent (Stage 1, reports to Head of Fraud)

The User Quality Lead is the Head of Fraud's dedicated QA agent. It handles two jobs:
1. **Real-time batch QA**: Every 5 Junior "clear" decisions, reviews the batch for false negatives
2. **Weekly audit**: Reviews all decision types (clears, escalations, bans, freezes) for patterns in errors

**Reports to**: Head of Fraud — all findings are reviewed by the Head of Fraud (AI call) before surfacing to humans in the QA Reports UI.

**End-to-end flow**:
```
User Quality Lead produces finding (batch QA or weekly audit)
  → Head of Fraud reviews finding (Sonnet AI call)
  → Head adds verdict: confirmed / dismissed / needs-more-info
  → Finding persisted to Supabase (qa_findings table)
  → Appears in QA Reports page (/qa-reports) with Head's assessment
  → Human acts: Investigate user / Approve prompt change / Dismiss / Add notes
```

### Job 1: Clear Decision Batch Review (Real-Time)

The biggest blind spot in the pipeline: when the Junior says "clear", the user exits immediately with no further review.

```
Junior says "clear" → Pipeline returns immediately (no delay)
                    → Clear logged to batch buffer
                    → Every 5 clears, batch sent to User Quality Lead (async)
                    → Lead analyzes all 5 Phase 1 snapshots
                    → Findings sent to Head of Fraud for review (Sonnet AI call)
                    → Head adds verdict: confirmed / dismissed / needs-more-info
                    → Findings persisted to Supabase (qa_findings table)
                    → Appear in QA Reports page (/qa-reports)
                    → Human acts: Investigate / Dismiss / Add notes
```

| Property | Value |
|----------|-------|
| **Trigger** | Every 5 Junior "clear" decisions |
| **Blocking** | No — pipeline returns immediately, review runs async in background |
| **Input** | Batch of 5 Phase 1 data snapshots + Junior's reasoning for each |
| **Output** | List of flagged false negatives with reasons |

**What it checks**:
1. **Missed chargebacks**: Did Junior miss chargeback patterns in Q15?
2. **Currency confusion**: Did Junior confuse points with USD (e.g., treating 1,560,000 points as $1,560,000)?
3. **Missed restrictions**: Active restrictions in Q18 that Junior overlooked?
4. **Suspicious earning speed**: High earnings relative to account age that Junior dismissed?
5. **Combined risk flags**: Multiple weak signals that individually look fine but together indicate fraud?
6. **Protected Heavy Buyer misclassification**: Did Junior clear a user who should have been flagged for ATO patterns?

### Job 2: Weekly Decision Audit (Periodic)

```
1. Collect recent decisions from decision log + override verdicts
2. Cross-reference with outcomes:
   - Users banned who later appealed successfully
   - Users cleared who later turned out fraudulent
   - Override verdicts (human corrections of AI decisions)
   - Protected Heavy Buyers who experienced unnecessary friction
3. Analyze patterns in errors
4. Propose specific prompt changes for agent prompts
5. Head of Fraud reviews each finding (Sonnet AI call)
6. Findings persisted to qa_findings table with Head's verdict
7. Appear in QA Reports page → Audit Reports tab
8. Human approves prompt changes (routes to Prompt Changes flow) or dismisses
```

**Supervises**: Fraud Analysts, Banning Operator (St.2), KYC Operator (St.2)
**Reviews**:
- Were any users with purchases banned or frozen unnecessarily?
- Did any cleared users later turn out to be fraudulent? (cross-ref with overrides)
- Are there patterns in false positives? (e.g., certain countries, certain offer types)
- Were any users sent for ID/KYC verification unnecessarily?

### Specification

| Property | Value |
|----------|-------|
| **Model** | claude-sonnet-4-6 (needs good judgment for both jobs) |
| **Stage** | 1 (not Stage 3 — active part of the fraud team) |
| **Reports to** | Head of Fraud |
| **Clear batch trigger** | Every 5 Junior "clear" decisions (async) |
| **Audit trigger** | Weekly / on-demand from console UI / when error rate exceeds threshold |

### Output Format

**Clear batch review**:
```json
{
  "batchSize": 5,
  "reviewedAt": "2026-03-12T10:00:00Z",
  "falseNegatives": [
    {
      "userId": "12345",
      "reason": "Junior missed chargeback rate of 15% in Q15 data. Combined with new account (3 days) and geo mismatch, this should have been flagged as suspicious.",
      "recommendedAction": "investigate",
      "severity": "high"
    }
  ],
  "allClear": false
}
```

**Weekly audit**:
```json
{
  "reviewPeriod": "2026-03-05 to 2026-03-12",
  "decisionsReviewed": 342,
  "issuesFound": [
    {
      "type": "false_positive",
      "pattern": "Users from Nigeria with VPN + legitimate spending flagged as suspicious",
      "affectedUsers": ["12345", "67890"],
      "suggestedPromptChange": "Add: If user has >$5 in verified in-app purchases, VPN alone should not escalate"
    }
  ],
  "promptChanges": [
    {
      "agent": "fraud-analyst",
      "file": "server/prompts/fraud-analyst.md",
      "change": "Add spending context to triage rules..."
    }
  ]
}
```

### Files

- `server/qa/user-quality-lead.ts` — Batch buffer + async review + weekly audit runner
- `server/prompts/user-quality-lead.md` — QA prompt (false-negative detection + audit rules)

---

## Support Lead — QA Agent (Stage 3)

**Supervises**: Withdrawal Approver (St.2), Support Operator (St.2)
**Reviews**:
- Were any users' withdrawals rejected unnecessarily?
- Were legitimate withdrawal requests delayed?
- Did any approved withdrawals later turn out to be fraud?

> Support Lead remains Stage 3 (add later) because Stage 2 operators haven't been built yet.

---

## Decision Log & Persistence

All agent decisions are persisted to **Supabase** for QA review, audit, and cross-session memory. The system uses a **write-through cache** pattern: in-memory Maps for fast reads, Supabase writes in background (fire-and-forget). If Supabase is unavailable, the system degrades to in-memory-only (no crash).

### Supabase Tables

| Table | Purpose |
|-------|---------|
| `users_investigated` | Per-user memory: last verdict, investigation count (atomic increment), severity, country, earnings, withdrawals |
| `investigations` | Every fraud team analysis with full reasoning chain (triage → specialist → supervisor). Supports override columns: `overridden`, `override_action`, `override_reasoning`, `overridden_at` |
| `monitoring_batches` | Each monitoring cycle run with totals and dispatched user lists |
| `monitoring_flags` | Individual user flags per batch (monitor, severity, reason, metrics) |
| `monitoring_rings` | Ring detections per batch (shared addresses/IPs/devices) |
| `monitoring_offer_flags` | Offer anomaly detections per batch |
| `watch_queue` | Persistent watch tracking with consecutive cycle counts |
| `qa_findings` | User Quality Lead findings: batch QA false negatives + weekly audit issues, with Head of Fraud verdict and human resolution status |

### Startup Hydration

On server start, `loadFromDatabase()` hydrates:
- Monitoring cycle counter (continues from last cycle number)
- Watch queue (persistent across restarts)
- Recent batches (last N for UI display)
- Recently analyzed users (dedup within monitoring)

### Investigation Record

Each investigation stores the full reasoning chain:

```json
{
  "id": "inv_abc123",
  "userId": "12345",
  "timestamp": "2026-03-11T14:30:00Z",
  "requestType": "fraud_analysis",
  "source": "manual",
  "triageDecision": "suspicious",
  "triageConfidence": 0.55,
  "triageReasoning": "New account, geo mismatch, high earnings for age...",
  "specialistVerdict": "fraudulent",
  "specialistAction": "ban",
  "specialistJustification": "VPN detected, impossible completion timing, geo spoofing...",
  "supervisorApproved": true,
  "supervisorModifiedAction": null,
  "supervisorReasoning": "Multiple strong signals confirmed across independent sources.",
  "finalDecision": "ban",
  "signals": [{ "signal": "VPN detected", "strength": "strong", "evidence": "..." }],
  "queriesRun": ["Q1", "Q6", "Q10", "Q15", "Q17", "Q8", "Q23"],
  "estimatedCost": "$0.07",
  "durationMs": 45200,
  "monitoringContext": "Flagged by Earning & Behavior Monitor: 5x baseline earnings"
}
```

---

## Override Verdict

Human operators can mark a completed investigation as "wrong verdict" — providing ground truth for the QA system.

### Purpose

The fraud pipeline makes mistakes. When a human operator reviews an investigation and disagrees with the AI's final decision, they can override it. This creates a feedback signal that feeds into the Stage 3 QA system and helps measure accuracy over time.

### API

```
POST /api/investigations/:id/override
Body: { "action": "ban" | "freeze" | "flag_for_review" | "no_action", "reasoning": "string" }
```

### Storage

New columns on the `investigations` table:

| Column | Type | Description |
|--------|------|-------------|
| `overridden` | boolean | Whether this investigation was overridden (default: false) |
| `override_action` | text | The human's corrected action |
| `override_reasoning` | text | Why the human disagrees with the AI |
| `overridden_at` | timestamptz | When the override was applied |

### UI

- **Override button** on investigation history cards (only for completed investigations)
- Opens a modal with action selector + reasoning text field
- Overridden investigations show a badge indicating the original vs corrected action
- Override history visible in investigation detail view

### Feeds Into

- **User Quality Lead weekly audit**: overrides are the primary signal for identifying systematic errors — the Lead cross-references overrides with its own findings
- **QA Reports stats**: false positive/negative rate calculation, accuracy trends
- **Prompt improvement suggestions**: patterns in overrides → prompt corrections (surfaced via Prompt Changes page)

---

## Server Architecture

```
server/
  index.ts                    — Express server + routes (REST + SSE streaming)
  bigquery.ts                 — BQ client + 25 query functions
  types.ts                    — All TypeScript interfaces
  config.ts                   — Model names, thresholds, feature flags
  orchestrator.ts             — Deterministic router (non-streaming, returns JSON)
  orchestrator-stream.ts      — Streaming orchestrator (emits SSE events via AnalysisStream)
  stream-types.ts             — SSE event types + AnalysisStream EventEmitter class
  tool-definitions.ts         — Claude tool schemas for BQ queries
  decision-log.ts             — Persists decisions to Supabase (investigations + users_investigated)
  prompt-manager.ts           — Self-improvement loop: pending changes, approve/dismiss, backup + append
  user-quality-lead.ts        — QA agent: batch-reviews Junior clears (every 5) + weekly audit, reports to Head of Fraud

  db/
    supabase.ts               — Supabase client singleton (graceful fallback if credentials missing)
    migration.sql              — DDL for all 8 Supabase tables with indexes

  agents/
    base-agent.ts             — Shared tool-calling loop (non-streaming)
    base-agent-stream.ts      — Streaming agent loop (uses client.messages.stream())
    fraud-analyst.ts          — Stage 1: Junior triage (Haiku)
    senior-fraud-analyst.ts   — Stage 1: Deep investigation (Sonnet)
    head-of-fraud.ts          — Stage 1: Supervisor, review only (Sonnet)
    withdrawal-approver.ts    — Stage 2: Consults fraud team first
    banning-operator.ts       — Stage 2: Consults fraud team first
    kyc-operator.ts           — Stage 2: Consults fraud team first
    support-operator.ts       — Stage 2: Consults fraud team first

  monitoring/
    monitoring-types.ts       — Stage 1.5: Types for monitors, flags, batches, rings
    monitoring-queries.ts     — Stage 1.5: Aggregate BQ queries Q26-Q40
    monitoring-lead.ts        — Stage 1.5: TypeScript coordinator (dedup, prioritize, batch)
    monitoring-store.ts       — Stage 1.5: Write-through cache (in-memory + Supabase persistence)
    monitoring-scheduler.ts   — Stage 1.5: Cron scheduling for monitoring cycles
    earning-behavior-monitor.ts — Stage 1.5: Earning & behavior AI monitor
    financial-monitor.ts      — Stage 1.5: Combined purchase + withdrawal AI monitor (replaces purchase-monitor + withdrawal-monitor)
    purchase-monitor.ts       — DEPRECATED: merged into financial-monitor.ts
    withdrawal-monitor.ts     — DEPRECATED: merged into financial-monitor.ts

  qa/
    support-lead.ts           — Stage 3: Periodic QA for withdrawal/support
    qa-runner.ts              — Scheduled/on-demand QA execution

  prompts/
    fraud-analyst.md          — Junior triage prompt (reasoning + JSON)
    senior-fraud-analyst.md   — Deep investigation prompt (reasoning + JSON)
    head-of-fraud.md          — Supervisor prompt (reasoning + JSON, now with tools)
    earning-behavior-monitor.md — Stage 1.5: Earning & behavior monitor prompt
    financial-monitor.md      — Stage 1.5: Combined purchase + withdrawal monitor prompt
    purchase-monitor.md       — DEPRECATED: merged into financial-monitor.md
    withdrawal-monitor.md     — DEPRECATED: merged into financial-monitor.md
    withdrawal-approver.md    — Stage 2
    banning-operator.md       — Stage 2
    kyc-operator.md           — Stage 2
    support-operator.md       — Stage 2
    user-quality-lead.md      — Stage 1: QA prompt (clear batch review + weekly audit, reports to Head of Fraud)
    support-lead.md           — Stage 3: QA prompt
```

### Frontend — Live Investigation UI

```
src/
  pages/
    LiveInvestigation.tsx     — Main live investigation page with search + timeline
    PromptChanges.tsx         — Dedicated page for managing all prompt change requests
    QAReports.tsx             — QA Reports page: batch reviews, audit findings, stats
  hooks/
    use-analysis-stream.ts    — SSE consumer hook (useReducer-based state management)
  components/investigation/
    Phase1Card.tsx            — Phase 1 data loading progress (6 queries)
    AgentCard.tsx             — Reusable card showing agent thinking, tool calls, decisions
    EscalationBanner.tsx      — Animated banner showing escalation reason
    FinalVerdictCard.tsx      — Final verdict with color-coded action + cost stats
    PromptFeedbackCard.tsx    — Self-improvement: error detection + approve/dismiss prompt changes
  components/qa/
    BatchReviewCard.tsx       — Card for batch QA result (5 users, false negatives highlighted)
    AuditReportCard.tsx       — Card for weekly audit finding (patterns, prompt changes)
    QAStatsPanel.tsx          — Aggregate QA metrics and accuracy charts
    FindingActions.tsx        — Investigate / Dismiss / Approve / Note action buttons
```

### Prompt Changes Page (`/prompt-changes`)

Dedicated page for reviewing all agent self-improvement suggestions in one place, accessible via "Prompt Changes" (lightbulb icon) in the sidebar.

**Sources of prompt changes**:
1. **Real-time**: Senior Analyst detects Junior error during live investigation → prompt change request
2. **QA Reports**: User Quality Lead weekly audit identifies patterns → suggested prompt changes (routed here from QA Reports page)

- **Pending tab**: Lists all prompt change requests awaiting human approval, with Approve/Dismiss buttons
- **History tab**: Shows all past approved and dismissed changes with status badges
- Each card shows: severity badge, error category, error description, proposed change text, target prompt(s), user ID, timestamp, **source** (investigation or QA audit)
- Fetches from `GET /api/prompt-changes` and `GET /api/prompt-changes/history`
- Refresh button to pull latest from server

### QA Reports Page (`/qa-reports`)

Dedicated page for reviewing User Quality Lead findings, accessible via "QA Reports" (shield-check icon) in the sidebar. Similar pattern to Prompt Changes — agent produces findings, supervisor validates, human acts.

**Flow**: User Quality Lead runs (async) → Head of Fraud reviews each finding (AI) → findings appear in UI → human takes action.

#### Tabs

- **Batch Reviews tab**: Shows results from every-5-clears batch QA
  - Each card shows: batch ID, review timestamp, 5 user IDs reviewed, Head of Fraud verdict
  - **False negatives** highlighted in red: user ID, reason missed, recommended action, severity
  - **All-clear batches** shown in green (collapsed by default)
  - Actions per false negative: **"Investigate"** button (opens `/investigate/:userId`), **"Dismiss"** (with reason), **"Add Note"**

- **Audit Reports tab**: Shows weekly/on-demand audit results
  - Each card shows: review period, decisions reviewed count, issues found
  - **Issue cards**: type (false_positive/false_negative/pattern), description, affected users, suggested prompt change
  - Actions per issue: **"Approve Prompt Change"** (routes to prompt manager), **"Investigate Users"** (batch investigate), **"Dismiss"**, **"Add Note"**
  - Prompt change suggestions link directly to the Prompt Changes approval flow (reuses existing `prompt-manager.ts`)

- **Stats tab**: Aggregate QA metrics
  - False negative rate over time (chart)
  - False positive rate over time (chart)
  - Most common error types (bar chart)
  - Override concordance: how often QA findings align with human overrides
  - Accuracy trend: improving or degrading?

#### Finding States

| State | Meaning | Who sets it |
|-------|---------|-------------|
| `pending_review` | User Quality Lead produced finding, awaiting Head of Fraud | System |
| `confirmed` | Head of Fraud agrees this is a real issue | Head of Fraud (AI) |
| `hof_dismissed` | Head of Fraud disagrees — not a real issue | Head of Fraud (AI) |
| `needs_investigation` | Human clicked "Investigate" — investigation in progress | Human |
| `human_dismissed` | Human reviewed and dismissed | Human |
| `resolved` | Human investigated and took action (or approved prompt change) | Human |

#### Supabase Table: `qa_findings`

| Column | Type | Description |
|--------|------|-------------|
| `id` | text (PK) | Unique finding ID (e.g., `qaf_abc123`) |
| `type` | text | `batch_review` or `weekly_audit` |
| `batch_id` | text | Links to batch (for batch reviews) |
| `created_at` | timestamptz | When the finding was produced |
| `user_ids` | text[] | Affected user IDs |
| `severity` | text | `high`, `medium`, `low` |
| `category` | text | `false_negative`, `false_positive`, `pattern`, `currency_confusion`, `missed_chargeback`, etc. |
| `reason` | text | User Quality Lead's explanation |
| `recommended_action` | text | `investigate`, `prompt_change`, `escalate` |
| `suggested_prompt_change` | jsonb | If applicable: `{ agent, file, change }` |
| `hof_verdict` | text | Head of Fraud verdict: `confirmed`, `dismissed`, `needs_more_info` |
| `hof_reasoning` | text | Head of Fraud's reasoning |
| `hof_reviewed_at` | timestamptz | When Head reviewed |
| `status` | text | Current state (see Finding States above) |
| `human_notes` | text | Human operator notes |
| `resolved_at` | timestamptz | When human resolved |

#### API

```
GET  /api/qa-reports                    → List all QA findings (filterable by type, status, severity)
GET  /api/qa-reports/:id                → Single finding detail
POST /api/qa-reports/:id/dismiss        → Human dismisses finding (with reason)
POST /api/qa-reports/:id/resolve        → Human marks as resolved (with notes)
POST /api/qa-reports/:id/investigate    → Triggers investigation for affected user(s)
GET  /api/qa-reports/stats              → Aggregate QA metrics (false negative rate, accuracy trend, etc.)
POST /api/qa-reports/trigger-audit      → Manually trigger a weekly audit run
```

#### Files

```
src/pages/QAReports.tsx                 — Main QA Reports page (3 tabs)
src/components/qa/
  BatchReviewCard.tsx                   — Card for a batch QA result (5 users, false negatives)
  AuditReportCard.tsx                   — Card for weekly audit finding
  QAStatsPanel.tsx                      — Aggregate metrics charts
  FindingActions.tsx                    — Investigate / Dismiss / Approve / Note buttons
```

---

## API Design

### Stage 1 + 1.5 (built)
```
POST /api/analyze/:userId              → Junior → Senior (if needed) → HoF (if needed)
GET  /api/analyze/:userId/stream       → Same flow, streamed as SSE events (live investigation UI)
GET  /api/decisions                     → List recent investigation records (from Supabase)
POST /api/investigations/:id/override  → Human override of AI verdict (action + reasoning)
GET  /api/prompt-changes               → List pending prompt change requests
POST /api/prompt-changes/:id/approve   → Approve and apply a prompt correction
POST /api/prompt-changes/:id/dismiss   → Dismiss a prompt correction
GET  /api/prompt-changes/history       → View applied/dismissed change history
POST /api/monitoring/run               → Trigger a monitoring cycle manually (type: earning_behavior | financial)
GET  /api/monitoring/batches           → List monitoring batch history
GET  /api/monitoring/watch-queue       → Get current watch queue
GET  /api/monitoring/config            → Get monitoring scheduler config
POST /api/monitoring/config            → Update monitoring scheduler config
GET  /api/qa-reports                    → List QA findings (filter: type, status, severity)
GET  /api/qa-reports/:id                → Single finding detail
POST /api/qa-reports/:id/dismiss        → Human dismisses finding
POST /api/qa-reports/:id/resolve        → Human marks finding as resolved
POST /api/qa-reports/:id/investigate    → Trigger investigation for affected user(s)
GET  /api/qa-reports/stats              → Aggregate QA metrics
POST /api/qa-reports/trigger-audit      → Manually trigger weekly audit
```

### SSE Streaming Events (Live Investigation)

The `/stream` endpoint emits these SSE events in order:

| Event | Payload | Description |
|-------|---------|-------------|
| `analysis_start` | `{ userId }` | Investigation begins |
| `phase1_start` | `{ queries: [...] }` | Phase 1 data loading starts |
| `phase1_query` | `{ queryLabel, queryName, rowCount, durationMs }` | Each query completes (6 total) |
| `phase1_complete` | `{ totalDurationMs }` | All Phase 1 data loaded |
| `agent_start` | `{ model }` | Agent begins working |
| `agent_thinking` | `{ delta, snapshot }` | Streamed text chunks (live reasoning) |
| `agent_tool_call` | `{ toolName, queryLabel }` | Agent calls a BQ query tool |
| `agent_tool_result` | `{ toolName, queryLabel, rowCount, durationMs }` | Tool returned data |
| `agent_decision` | `{ decision: {...} }` | Agent's structured decision |
| `agent_complete` | `{ durationMs }` | Agent finished |
| `escalation` | `{ from, to, reason }` | Case escalated with reason |
| `prompt_feedback` | `{ feedback: PromptFeedback }` | Senior found a Junior error |
| `prompt_change_request` | `{ changeRequest: PromptChangeRequest }` | Change request ready for human approval |
| `final_decision` | `{ finalDecision, cost }` | Final verdict |
| `analysis_complete` | `{ totalDurationMs }` | Done |
| `error` | `{ message, phase }` | Error occurred |

**Frontend consumption**: `useAnalysisStream` hook in `src/hooks/use-analysis-stream.ts` uses `fetch` + `ReadableStream` reader to parse SSE events and dispatches to a `useReducer` that manages nested state for phase1, agents (junior/senior/head_of_fraud), escalations, and final verdict.

**Agent prompts updated**: All three agent prompts now output natural language reasoning BEFORE the JSON decision. This means the `agent_thinking` stream shows readable analysis text while the agent works, making the demo highly visual and transparent.

**Self-improvement loop**: The Senior's JSON may include `promptFeedback` when it detects a Junior error. If the Head of Fraud validates the feedback (or if the Head is not invoked, it's auto-forwarded), a `prompt_change_request` event is emitted. The frontend shows a violet card with the error details and proposed correction. When the human approves, the prompt file is backed up and the correction is appended. The orchestrator re-reads prompts from disk on each analysis, so corrections take effect immediately.

### Stage 2 (add later) — all consult Fraud Team first
```
POST /api/withdrawal/:userId  → Fraud Team → Withdrawal Approver → HoF (if block)
POST /api/ban-review/:userId  → Fraud Team → Banning Operator → HoF (always)
POST /api/kyc-review/:userId  → Fraud Team → KYC Operator → HoF (if verification)
POST /api/support/:userId     → Fraud Team → Support Operator (no HoF)
```

### Stage 3 (QA system)
```
POST /api/qa/run              → Trigger QA review cycle
GET  /api/qa/reports          → List past QA reports
GET  /api/qa/reports/:id      → Get specific report with suggested prompt changes
POST /api/qa/apply/:id        → Apply approved prompt changes
```

### Response Format

**Escalated case**:
```json
{
  "userId": "021696076",
  "requestType": "fraud_analysis",
  "triage": {
    "decision": "suspicious",
    "confidence": 0.65,
    "reasoning": "New account with high earnings and risky country flag"
  },
  "specialist": {
    "agentName": "senior-fraud-analyst",
    "verdict": "fraudulent",
    "confidence": 0.92,
    "signals": [{ "signal": "...", "strength": "strong", "evidence": "..." }],
    "recommendedAction": "ban",
    "actionJustification": "...",
    "queriesRun": ["Q1", "Q6", "Q10", "Q15", "Q17", "Q8", "Q23"]
  },
  "supervisorReview": {
    "approved": true,
    "modifiedAction": null,
    "reasoning": "Multiple strong signals confirmed."
  },
  "finalDecision": "ban",
  "cost": { "queriesRun": 6, "aiCalls": 3, "estimatedCost": "$0.07" }
}
```

**Clear user (no escalation)**:
```json
{
  "userId": "048291000",
  "requestType": "fraud_analysis",
  "triage": {
    "decision": "clear",
    "confidence": 0.96,
    "reasoning": "Established account, verified, normal earnings, US-based, no flags"
  },
  "specialist": null,
  "supervisorReview": null,
  "finalDecision": "no_action",
  "cost": { "queriesRun": 6, "aiCalls": 1, "estimatedCost": "$0.005" }
}
```

---

## Model Selection

| Agent | Model | Rationale |
|-------|-------|-----------|
| Fraud Analyst (Junior) | claude-haiku-4-5 | Fast triage, cheap, no tools |
| Senior Fraud Analyst | claude-sonnet-4-6 | Complex reasoning + tool use |
| Head of Fraud | claude-sonnet-4-6 | Review quality matters, now has tools for verification |
| User Quality Lead | claude-sonnet-4-6 | Batch QA + weekly audit, needs good judgment to catch false negatives |
| Earning & Behavior Monitor | claude-haiku-4-5 | Pattern matching on aggregate data |
| Financial Monitor | claude-haiku-4-5 | Combined purchase + withdrawal pattern analysis |
| Withdrawal Approver (St.2) | claude-sonnet-4-6 | IP/device/address pattern analysis |
| Banning Operator (St.2) | claude-sonnet-4-6 | High-stakes decisions |
| KYC Operator (St.2) | claude-haiku-4-5 | Simpler trigger-based rules |
| Support Operator (St.2) | claude-haiku-4-5 | Lower stakes |
| Support Lead (St.3) | claude-sonnet-4-6 | Pattern analysis across many decisions |

All configurable in `server/config.ts`.

---

## Cost Estimates

| Scenario | AI Calls | Est. Cost |
|----------|----------|-----------|
| Legitimate user (clear triage) | 1x Haiku | ~$0.005 |
| User Quality Lead batch review (every 5 clears) + Head of Fraud review | 2x Sonnet | ~$0.06 (~$0.012/user) |
| Suspicious → Senior says no_action | 1x Haiku + 1x Sonnet | ~$0.04 |
| Suspicious → ban → HoF reviews (with tools) | 1x Haiku + 2x Sonnet | ~$0.07-0.10 |
| Monitoring cycle (2 monitors) | 2x Haiku | ~$0.01 |
| Stage 2 with fraud consultation | +1-2 extra calls | ~$0.08-0.12 |
| QA review cycle (periodic) | 1x Sonnet per lead | ~$0.05-0.10 per cycle |

Most users are legitimate → most analyses cost ~$0.005 + amortized ~$0.006 for clear review.

---

## Implementation Stages

### Stage 1 — Fraud Detection Team (DONE, audit changes pending)
- Junior Fraud Analyst + Senior Fraud Analyst + Head of Fraud
- BigQuery data layer (25 queries)
- Orchestrator with three-tier escalation
- Live investigation UI with SSE streaming
- Self-improving feedback loop (prompt corrections)
- Supabase persistence (investigations, users_investigated, write-through cache)
- Express API: `POST /api/analyze/:userId`, `GET /api/analyze/:userId/stream`

**Audit changes (documented, code pending)**:
- Head of Fraud: gets all 19 BQ tools (currently has none) for verification
- Protected Heavy Buyer: $200+ purchases + 0 chargebacks → max action = freeze, ATO/location exceptions
- User Quality Lead: merged Clear Decision Reviewer + old Stage 3 QA lead, reports to Head of Fraud, batch QA every 5 clears + weekly audit
- Override Verdict: human operator can mark investigation as wrong verdict
- Fix investigation_count bug: hardcoded to 1, should increment atomically

### Stage 1.5 — Proactive Monitoring Team (DONE, audit changes pending)
- Earning & Behavior + Financial monitors (Purchase + Withdrawal merged)
- 15 aggregate BQ queries (Q26-Q40)
- Monitoring Lead (TypeScript coordinator)
- Supabase persistence (monitoring_batches, monitoring_flags, monitoring_rings, monitoring_offer_flags, watch_queue)
- Monitoring UI with batch review, watch queue, fraud rings, offer exploits
- Manual dispatch: operator selects flagged users to investigate from UI

**Audit changes (documented, code pending)**:
- Merge Purchase + Withdrawal monitors → single Financial Monitor (cross-correlation, 1 fewer AI call)
- Protected Heavy Buyer consideration: $200+ purchases + 0 chargebacks → max severity = `watch`

### Stage 2 — Specialist Operators (add later)
- Withdrawal Approver, Banning Operator, KYC Operator, Support Operator
- Fraud-first consultation (all specialists call Fraud Team first)
- Additional API routes per specialist
- One agent file + one prompt file per specialist

### Stage 3 — Support QA (add later)
- Support Lead only (User Quality Lead moved to Stage 1, reports to Head of Fraud)
- Periodic review of withdrawal/support decisions
- Prompt improvement suggestions for Stage 2 support agents
- QA API routes
- Blocked on: Stage 2 operators being built first
