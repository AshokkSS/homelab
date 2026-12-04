# Newsflow: an autonomous news and price-action trading engine

*Private repo. Python, FastAPI, Postgres, deployed on Railway.*

Newsflow trades a few commodities (gold, silver, oil) on MetaTrader 5 through a broker API. It combines two kinds of signal:
- **News engine:** economic releases are parsed for their *surprise* versus the forecast, and unstructured headlines are classified by an LLM into category, direction and confidence. A technical-analysis score, a session filter, an entry delay and position sizing decide whether to trade.
- **Price-action engine:** scans for "smart money" structures (fair value gaps, changes of character, breaks of structure, order blocks, VWAP). Where news and structure agree, a confluence layer scales the position.

A monitor then manages open trades: trailing stops, break-even stops and expiry.

```mermaid
flowchart TB
  F[News feeds] --> P[Release parser + LLM classifier]
  P --> N[News engine]
  M[Market data] --> S[Price-action scanner]
  N --> C[Confluence + risk sizing]
  S --> C
  C --> B[Broker API] --> MO[Trade monitor]
  B --> DB[(Postgres: trades, signals, audit)]
```

## How it was built
- **330+ commits and ~480 tests**, developed with Claude Code and reviewed by Codex.
- **Six custom agent skills** encode the project's operating procedures:
  - `status` and `production-audit`: is it safe to keep running or to deploy?
  - `trade-review` and `strategy-review`: daily and weekly analysis from the live database.
  - `backtest`, plus `change`: one ranked proposal taken end to end through tests, a replay, security review and cross-agent review.
- **Autonomous nightly loop.** A scheduled agent reviews the day's trades, reviews each strategy's performance, and may ship one improvement. It's limited to one change per run, at least two trading days apart, with a 3-hour watchdog, and every change carries a commit trailer marking it autonomous.
- **Read-only access to production.** Analysis uses a SELECT-only Postgres role. Snapshot and report scripts write evidence to dated research notes, never to the live database.
- **Safety over cleverness.** Strategy cohorts that underperform are *paused* (kept as observation cohorts) rather than deleted, and every exit decision is recorded in an audit table. Storage costs were cut by retiring a high-volume price log once the audit showed it wasn't needed.

## What it shows
Running AI agents against a **live, money-moving system**: least-privilege data access, change budgets, audit trails, replays before deploys, and a human-readable research trail of every decision.
