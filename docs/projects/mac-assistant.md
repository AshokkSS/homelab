# mac-assistant (and Lexi)

*Private repo. Python (mostly standard library), launchd, Ollama and llama.cpp, a small Swift notifier.*

It started as a local AI that keeps the Mac tidy and grew into **Lexi**, a background assistant. Model inference runs on the Mac. See also [Lexi](../lexi.md) and [Local AI](../local-ai.md).

## Parts
| Part | What it does |
|---|---|
| `ai` command | Chat with a local model that can search (Spotlight), read, list, open and, with your OK, move files. "How much was my last energy bill?" reads the PDF and answers. |
| Downloads organiser | Sorts new downloads by type the moment they land, and bins old installers. |
| Document filer | Reads documents and files them as `Documents/Personal/<Category>/<YYYY-MM> <Title>` using the local model. |
| Project caretaker | Runs registered checks on my repos hourly in isolated git worktrees, attempts local-model repairs that need my approval to apply, and writes "where I left off" summaries when I'm idle. |
| Lexi health jobs | Nightly Home Assistant backup and safe-order updates. Mac health sampling with quiet, de-duplicated alerts and a daily report to Obsidian. |
| Heavy/light switcher | Runs a 27B model only while the Mac is idle and preempts it in about 1.5 s. |
| Storage cleaner | A Mint-style "X GB can be freed" review page. Nothing is deleted until you tick and confirm. |
| Lexi.app | A tiny Swift app for notifications that open links when clicked, and a status pill in the notch. |

## How it was built
- **232 tests.** Side-effecting paths (sending, deleting, launchd) are guarded in tests, after an early incident where a test reached a real send path through a default argument.
- **Every big feature had a Codex design review and then code review until approved:** the switcher took 5 rounds, the storage cleaner 4, the deals monitor 6.
- **The switcher's design** shows the care involved:
  - inference demand is registered under a lock before the model loads;
  - a fast thread watches for demand and pause requests every 0.1 s;
  - a slow thread watches idle time, memory pressure, swap growth, temperature and the schedule window;
  - the supervisor kills only processes carrying its own tag;
  - a job queue separates interruptions from real failures.
- **Security in the storage cleaner's review page:**
  - it's single-use and served only to this Mac;
  - POSTs are checked with an Origin header and a nonce;
  - a strict content security policy;
  - nothing is pre-ticked;
  - every path is re-checked just before acting.

## What it shows
Turning a local LLM into something useful every day: tool calling with consent, background scheduling, resource-aware model management, and defensive design around anything that touches files.
