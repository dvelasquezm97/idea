# Fraud Guardian Console - Project Overview

## Product
Fraud Guardian Console for Freecash.com

## Goal
Automate fraud operations currently done manually by humans through an outdated panel.

## Users
- **Primary**: Head of Fraud & Head of Freecash.com (non-technical, visit ~2x/day)
- **Stakeholder**: CFO (needs high-level analytics view)

## Key Problems
1. Manual fraud ops are expensive, error-prone, high operational load
2. Non-technical team needs a monitoring interface
3. No executive dashboard for CFO (withdrawals, fraud caught, geo risk, bans)
4. No automated user quality scoring (beyond fraud - behavior, signup time, etc.)

## Architecture Decisions
- UI started as Lovable sketch; Claude Code is main builder
- Model selection: always evaluate Anthropic vs Gemini vs OpenAI for cost-effectiveness
- Data: BigQuery now → REST API later (abstraction layer)
- Actions: Recommend-only for MVP → API execution later
