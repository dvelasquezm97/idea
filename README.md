# Fraud Guardian Console

Automated fraud detection and operations management for Freecash.com.

## What is this?

A console that automates fraud operations currently done manually — analyzing users, detecting fraud patterns, and recommending actions (approve, ban, request KYC). Built for non-technical fraud/support teams to monitor daily operations.

## Documentation

All project documentation lives in the [`docs/`](docs/) folder:

- [Project Overview](docs/project-overview.md) — goals, users, problems we're solving
- [Project Plan](docs/project-plan.md) — stages, sub-stages, current status
- [Tech Decisions](docs/tech-decisions.md) — stack, AI model strategy, architecture
- [Tools & Skills](docs/tools-and-skills.md) — commands, hooks, skills, MCP servers, and when we use them

### Fraud Operations
- [Fraud Detection](docs/fraud-detection.md) — how to identify fraudulent users (central knowledge base)
  - [Withdrawal Approval](docs/withdrawal-approval.md) — how to evaluate and approve/deny withdrawals
  - [Banning & Unbanning](docs/banning-unbanning.md) — when and how to ban/unban users
  - [ID/KYC Verification](docs/id-kyc-verification.md) — when to request identity verification

## Tech Stack

- **Frontend**: Vite + React + TypeScript + Tailwind CSS + shadcn/ui
- **Data**: BigQuery (current) → REST API (future)
- **Testing**: Vitest + Playwright

## Getting Started

```sh
# Install dependencies
npm install

# Start dev server
npm run dev
```

## Current Status

**Stage 1 — Fraud Detection Agent (MVP)**: Approved, in progress.

See [Project Plan](docs/project-plan.md) for details.
