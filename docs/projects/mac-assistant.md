# mac-assistant (and Lexi)

*Private repo. Python (mostly standard library), launchd, Ollama and llama.cpp, a small Swift notifier.*

It started as a local AI that keeps the Mac tidy and grew into **Lexi**, a background assistant. Model inference runs on the Mac. See also [Lexi](../lexi.md) and [Local AI](../local-ai.md).

## Parts
| Part | What it does |
|---|---|
| `ai` command | Chat with a local model that can search (Spotlight), read, list, open and, with your OK, move files. "How much was my last energy bill?" reads the PDF and answers. |
| Downloads organiser | Sorts new downloads by type the moment they land, and bins old installers. |
| Document filer | Reads documents and files them as `Documents/Personal/<Category>/<YYYY-MM> <Title>` using the local model. |
| Project caretaker | Runs registered checks on my repos hourly in isolated git worktrees, attempts local-model repairs that need my approval to apply, and writes "where I left off" summaries when I'm idle. Its model calls use the swapper's lowest-priority lane: Qwen 4 when it fits, the 12B only when Qwen can't run, and the work waits whenever anything else wants the models. Checks that only time out (always when the Mac was deep in swap, never broken code) are re-run 15 min later and only flagged after three in a row. |
| Lexi health jobs | Nightly Home Assistant backup and safe-order updates. Mac health sampling with quiet, de-duplicated alerts and a daily report to Obsidian. |
| Heavy/light switcher | Runs a heavy local model (Qwen 4 35B-A3B) while I'm away and preempts it in about 1.5 s. It judges memory by pressure and the model's own progress rather than swap, and makes room first by closing a short opt-in list of apps politely. |
| Model swapper | One local OpenAI-compatible endpoint for coding agents. It serves Qwen 4 while I'm at the Mac when it fits, otherwise the 12B, and live coding takes priority over Lexi's background jobs, which defer until the session ends. Agents can pick "auto", Qwen or the 12B by name. Background work (the caretaker) gets its own lowest priority: it never delays a coding session or a Lexi request, and is stopped the moment one arrives. |
| Mail watcher | Reads Gmail read-only every 30 s and pushes only what needs me: replies in threads I wrote in and time-sensitive updates. Rules go first, then the local 12B model. Sender-authentication and lookalike checks keep phishing out of pushes, and the rest waits for an evening digest. |
| Pi-hole watcher | Reviews what the home DNS blocker blocks and flags domains that sites actually need (payments, checkout redirects), using rules, the local model, and a nightly second opinion from Claude with no tools. |
| Data-removal requests | Sends UK GDPR erasure requests to data brokers through a guarded sender and tracks the replies. |
| Phone notifications | Every Lexi notification is mirrored to the phone. Mail pushes carry only the sender and subject. |
| Live stats | Every 30 minutes it gathers usage numbers (agent and local-model tokens, DNS blocks, self-hosted photos) and writes them to a small public JSON file with one GitHub API call. The badges at the top of this repo's README read that file live, so updates need no commits. Every value must be a plain count and pass the showcase's never-public patterns before it's sent. |
| Storage cleaner | A Mint-style "X GB can be freed" review page. Nothing is deleted until you tick and confirm. |
| Lexi.app | A tiny Swift app for notifications that open links when clicked, and a status pill in the notch. |

## How it was built
- **524 tests.** Side-effecting paths (sending, deleting, launchd) are guarded in tests, after an early incident where a test reached a real send path through a default argument.
- **Every big feature had a Codex design review and then code review until approved:** the model swapper took 4 design rounds and 4 code rounds, its background lane a design review plus 4 code rounds, the switcher 5, the storage cleaner 4, the deals monitor 6, the data-removal sender 3, and the mail watcher a design review plus 6 rounds.
- **The switcher's design** shows the care involved:
  - inference demand is registered under a lock before the model loads;
  - a fast thread watches for demand and pause requests every 0.1 s;
  - a slow thread watches idle time, memory pressure, the job's progress, temperature and free disk;
  - the supervisor kills only processes carrying its own tag;
  - a job queue separates interruptions from real failures.
- **Security in the storage cleaner's review page:**
  - it's single-use and served only to this Mac;
  - POSTs are checked with an Origin header and a nonce;
  - a strict content security policy;
  - nothing is pre-ticked;
  - every path is re-checked just before acting.

## Recent work, in more detail
- **Priorities between people and background jobs.** Every request for the shared model is now tagged as mine or as a scheduled job. A coding session gives way only to mine. Jobs that must keep running (mail) get an immediate "busy" answer and try later, never blocking, and a starting session gets the model before queued jobs. Codex review took three rounds, catching a voice-request misclassification and two ways mail could still block.
- **Replacing the heavy model after a measured benchmark.** Seven builds were compared on speed, five mock agent tasks and three real bugs given as symptom-only briefs with hidden checks ([details](../local-ai.md)). Qwen 4 35B-A3B at 2-bit won: about 80 tok/s against 19.5 for the 27B, with the same or better bug-fix rate. Both the idle-time jobs and the coding endpoint moved to it, on a llama.cpp built from source for its lazy-loaded lookup table and MTP head, and the memory rules were reset to its measured size.
- **Running a 27B model next to everyday apps on 24 GB.** The first version stopped the model whenever swap grew, so it rarely ran while apps were left open. Now:
  - it starts if the model fits beside what macOS can't page out;
  - it stops at once on critical memory pressure;
  - on sustained warning pressure it stops only if the model slows to a crawl;
  - reading the prompt and generating are judged separately, with a hard time limit per job.

  Measured in the first session under the new rules: 24–25 tokens/s with about 87% of speculative drafts accepted, at warning-level pressure.
- **Mail triage that's tested on real mail before it's switched on.** A replay command runs the whole pipeline over past days without notifying anyone. Over three days it would have pushed 14 of 370 emails, and every one that needed action was among them. The replay also exposed rotating-sender phishing that passed authentication, which is why lookalike checks exist. Delivery is at-least-once with per-channel retries, and the mailbox cursor moves in the same commit as the saved message.
- **A sender that can't overshare.** Each data-removal letter is re-rendered from its template and must match byte-for-byte before it goes out. Its recipient must be on an allowlist, and a block-list stops addresses, dates of birth and ID numbers. A ledger claims each send atomically, so nothing is sent twice, and replies only count if Gmail authenticated them.

- **A model swapper built from measurements, not guesses.** Coding agents talk to one endpoint inside the switcher's supervisor, so there is a single owner for the 27B model. The model server inherits the lock that stops the 12B from loading, so even a supervisor crash can't leave both models in memory (tested with the real server). Its memory rules were tuned on recorded sessions: with the 27B loaded, warning-level pressure was normal (78% of a 17-minute session, never critical), and every "warning for N seconds" limit from 20 s to 3 min would have cut working sessions. So warning alone no longer stops it; sustained heavy swapping or critical pressure does.
- **A background lane that loses every race on purpose.** The caretaker's model calls share the swapper with coding agents and Lexi, but must never hold them up. Each request is checked again right before it's sent, and the model server gets a fresh API key every time it starts, so a request meant for a background session that a coding session has just replaced is refused by the new server instead of reaching it. A 12B fallback that gets cancelled keeps being unloaded until the request is over. Tried live under a full-core build, one slow process listing stopped a session and the request was reported as failed; now the watchdog needs two failed reads in a row, and a session that ends mid-request means "try later". Review rounds found these races; each has a regression test that fails when the fix is removed.
- **Picking models by experiment.** The same five mock coding tasks (a bug fix, a small feature, finding bugs in a function, a shell script, a cross-file rename), each with an automatic check: the 27B model at 2-bit did 5 of 5 in about 10 minutes with no malformed tool calls; the 12B did 4 of 5 in 22 minutes with 9. A fast 24B mixture-of-experts model was three times quicker and barely touched memory, but kept sending malformed tool calls, so it wasn't kept.
- **Tests that can't touch the live system.** Two tests were found taking the real model lock, which stopped a live model session; a tracer now confirms no test touches the assistant's real state.

## What it shows
Turning a local LLM into something useful every day: tool calling with consent, background scheduling, resource-aware model management, and defensive design around anything that touches files.
