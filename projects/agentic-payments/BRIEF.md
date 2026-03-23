# Project Brief: Agentic Payment Orchestrator

## Overview
A portfolio project demonstrating autonomous AI agents that can access and orchestrate payment rails — initiating, routing, and executing payments without human intervention for each transaction, while maintaining compliance, fraud controls, and full audit trails.

Inspired by Mastercard's investment in agentic AI payment infrastructure (2026 hiring push). Designed as a showcase piece for roles at the intersection of AI and fintech.

## The Core Idea
An SME owner says: "Pay all outstanding supplier invoices under $1,000 and flag anything above for my review."

The agent reads the invoice list, matches recipients, checks balances, selects the optimal payment rail, executes payments autonomously, flags exceptions for human approval, and produces a full audit report — all in under 30 seconds.

## Architecture

### Layer 1: Agent Core
- LangGraph stateful agent with payment tool definitions
- Tools: `initiate_payment()`, `check_balance()`, `get_exchange_rate()`, `validate_recipient()`, `get_transaction_status()`
- Auto-approve under $500 SGD, human-in-the-loop escalation above threshold
- Full decision log with LLM reasoning trace per transaction

### Layer 2: Multi-Rail Intelligence
- Agent selects optimal payment rail based on: currency, amount, speed, cost
- USD to US vendor → Wise (cheapest, 1-2 days)
- Urgent SGD local → PayNow / bank transfer (instant)
- Cross-border with audit trail → USDC stablecoin (Circle)
- SEA multi-currency → Airwallex

### Layer 3: Compliance and Governance
- Spending policy enforcement (daily/monthly limits per category)
- Recipient whitelist and blacklist management
- Suspicious pattern detection (same recipient 3x in 1 hour → flag)
- Immutable audit log per transaction
- Human override and escalation flow with approval UI

## Payment Rails (Sandbox APIs)
- **Airwallex** — airwallex.com/api (SGD + SEA multi-currency, primary rail)
- **Circle USDC** — circle.com/en/developers (stablecoin, programmable money)
- **Wise API** — wise.com/api (cross-border, cheapest FX)
- **Stripe** — stripe.com/docs (card payments, payouts)
- **PayPal** — developer.paypal.com (consumer/SME baseline)

## Tech Stack
- Python 3.11+
- LangGraph (agent orchestration)
- Claude API / OpenAI GPT-4o (LLM reasoning)
- FastAPI (REST API layer)
- Streamlit (demo dashboard)
- SQLite / PostgreSQL (audit log and state)
- Airwallex + Circle sandbox APIs

## 6-Week Build Plan
- **Week 1:** Project scaffold, API sandbox setup (Airwallex + Circle), data models
- **Week 2:** Payment tool definitions, basic agent loop, single-rail execution
- **Week 3:** Multi-rail routing logic, exchange rate comparison, rail selection agent
- **Week 4:** Compliance layer — spending limits, recipient validation, pattern detection
- **Week 5:** Streamlit dashboard, human approval flow, audit log UI
- **Week 6:** Demo data, end-to-end testing, README and portfolio write-up

## Demo Script (Portfolio Pitch)
"An SME owner tells the agent to pay all outstanding supplier invoices under $1,000 and flag anything above for review. The agent reads 9 invoices, validates recipients, selects the optimal rail per transaction, executes 7 payments autonomously, flags 2 for human approval, and produces a full audit report in under 30 seconds."

Hits every key theme from Mastercard's agentic payments JD: autonomous agents, payment rail integration, autonomy levels, human-in-the-loop, compliance controls, SME applications.

## GitHub Repository
- Repo: `agentic-payment-orchestrator`
- GitHub: drjjchen
- URL: https://github.com/drjjchen/agentic-payment-orchestrator

## Status
- Brief: ✅ Done — 20 Mar 2026
- GitHub repo: In progress
- API sandboxes: To set up
- Build: Not started
