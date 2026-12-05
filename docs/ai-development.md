# How I build with AI

The projects here were built with AI coding agents. Not by pasting snippets, but by running a process: specs, design reviews, tests, a second model as reviewer, and agents with clearly bounded autonomy. This page explains that process and the tooling I built to support it.

## The process
```mermaid
flowchart LR
  I[Idea / requirement] --> D[Design doc]
  D --> DR{Codex<br/>design review}
  DR -- findings --> D
  DR -- APPROVE --> S[Build in thin slices<br/>tests first]
  S --> CR{Codex<br/>code review}
  CR -- REQUEST CHANGES --> F[Fix + regression test<br/>that fails on old code] --> CR
  CR -- APPROVE --> M[Merge / deploy]
  M --> V[Verify on the real thing<br/>device, server, live data]
```

1. **Write the design first.** For anything non-trivial, Claude Code writes a design doc (data model, failure modes, safety rules) before any code.
2. **A second model attacks the design.** Codex gets a self-contained brief and is asked to *find what's wrong*. The iPhone app's design went through four rounds and seven revisions before a line of Swift was written.
3. **Thin slices with tests.** Core logic first, as pure functions with tests, then the UI, then the integrations. Each slice gets committed.
4. **Review until it's approved.** Codex reviews each slice and returns APPROVE or REQUEST CHANGES with numbered findings. Each fix comes with a test, ideally one that fails on the previous commit. Typical features took 4–7 rounds.
5. **Verify on the real thing.** Install on the phone, run on the server, read the live database (read-only). A green test suite isn't the finish line.

## Numbers from the projects here
A snapshot from 4 Dec 2026. Commits count all branches. Tests are test cases defined in each repo (Trackers' figure is from its own README), which shows scope, not correctness. Review rounds are the documented ones.

| Project | Commits | Tests | Reviewed by Codex |
|---|---|---|---|
| Newsflow (trading engine) | 330+ | ~480 | Changes made through its `change` skill, plus autonomous nightly reviews |
| Mac assistant / Lexi | 42 | 329 | Switcher 5 rounds, storage cleaner 4, deals monitor 6, mail watcher 6 |
| Cut (iPhone + Watch) | 30 | ~160 | Design 4 rounds, each feature 4–5 rounds |
| Trackers research | 76 | 232 offline (reported by the repo) | Research checkpoints |
| Chrome extension | 5 | 24 | Privacy and permissions review |

## Agents with bounded autonomy
The goal is agents that **do work while I'm away**, safely:
- **Overnight builds.** The iPhone app's core, data layer, screens, watch app and backup/restore were built in one overnight session. The agent worked in slices, got each one approved by Codex, kept a `PROGRESS.md` handover up to date, and stopped at anything needing me (signing in to Xcode).
- **Autonomous trading reviews.** Every night a Claude run reviews the day's trades from the live database, reviews strategy performance, and may make **one** ranked change. Guardrails:
  - at most one change per run, at least two trading days apart;
  - every change goes through tests, a security review, a Codex review and a before/after replay;
  - a 3-hour watchdog;
  - a read-only database role for all analysis.
- **Background jobs on the Mac.** Lexi runs nightly Home Assistant backups and updates, Mac health monitoring, and idle-time jobs on a local 27B model. Anything outward-facing waits for a yes.

## Custom skills and tools I built
| | What it does |
|---|---|
| `agent-dialogue` | A persistent Claude ↔ Codex conversation. It resumes sessions by ID, runs read-only by default, and logs every turn to Obsidian so I can follow a review live. It's how every Codex review on this page happened. |
| `obsidian-vault` | Gives agents a shared, human-readable memory: Daily notes, Project notes and decision logs, with rules about what they may and may not touch. |
| One skills repo for two agents | Shared skills (TDD, debugging, code review, incremental delivery, git) are symlinked into both Claude Code and Codex, so both follow the same playbook. Vendored skills are read first and pinned to a commit. |
| Project skills for Newsflow | Six project-specific skills: `status` (live health), `trade-review`, `strategy-review`, `backtest`, `change` (one proposal → branch → tests → replay → security + cross-agent review → deploy) and `production-audit` (duplicate orders, kill switches, restart safety). |
| [`har-trim`](../tools/har-trim) | Turns megabyte browser captures into a compact, redacted summary of the API calls that a model can reason about. |
| Secret-gated publishing | Every push is blocked unless a gitleaks scan of the tree and the full history is clean. Configs are exported through allowlists with automatic redaction. This repo was built that way. |
| Heavy/light model switcher | Lets a 27B local model do background work only while the Mac is idle, and hands memory back within about 1.5 s. See [Local AI](local-ai.md). |
| `qwen-task` (delegating to the local model) | Claude or Codex writes a precise brief; the local 27B does the change in an isolated git worktree; the tool runs the check itself and hands back a patch for review, and nothing reaches the repo until the manager applies it. Process handling was hardened over 8 Codex review rounds (every signal provably reaches only the task's own processes, a lease protects running tasks from cleanup, failed output capture is never reported as success), with 23 offline tests using a fake agent. Two sets of tests in my repos were written this way and merged. |

## Habits that make AI-written code trustworthy
- **Safety rules live in the design**, not in the agent's good intentions: confirm before sending, no deletes without a click, read-only roles for live data.
- **Incidents become rules.** When a test once reached a real "send" path through a default argument, that became a standing rule for both agents.
- **Untrusted input stays data.** Web pages, emails and screen content are never treated as instructions.
- **Every piece of work ends with a handover**: a summary plus a ready-to-paste prompt for the next step.
