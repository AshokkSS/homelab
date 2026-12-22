# homelab

<!-- stats:start -->
<div align="center">

### ⚡ Live from the homelab

![Claude Code](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgist.githubusercontent.com%2FAshokkSS%2F87bf80d7dfbec0d1d7d1ad94b6ac32e5%2Fraw%2Fhomelab-stats.json&query=%24.claude&label=Claude%20Code&style=for-the-badge&color=D97757&labelColor=1f2328&cacheSeconds=1800&logo=anthropic&logoColor=white) ![Codex](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgist.githubusercontent.com%2FAshokkSS%2F87bf80d7dfbec0d1d7d1ad94b6ac32e5%2Fraw%2Fhomelab-stats.json&query=%24.codex&label=Codex&style=for-the-badge&color=412991&labelColor=1f2328&cacheSeconds=1800&logo=openai&logoColor=white) ![Claude ↔ Codex reviews](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgist.githubusercontent.com%2FAshokkSS%2F87bf80d7dfbec0d1d7d1ad94b6ac32e5%2Fraw%2Fhomelab-stats.json&query=%24.reviews&label=Claude%20%E2%86%94%20Codex%20reviews&style=for-the-badge&color=6E56CF&labelColor=1f2328&cacheSeconds=1800)

![Gemma 12B · local](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgist.githubusercontent.com%2FAshokkSS%2F87bf80d7dfbec0d1d7d1ad94b6ac32e5%2Fraw%2Fhomelab-stats.json&query=%24.gemma&label=Gemma%2012B%20%C2%B7%20local&style=for-the-badge&color=1A73E8&labelColor=1f2328&cacheSeconds=1800&logo=google&logoColor=white) ![Qwen 27B · local](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgist.githubusercontent.com%2FAshokkSS%2F87bf80d7dfbec0d1d7d1ad94b6ac32e5%2Fraw%2Fhomelab-stats.json&query=%24.qwen&label=Qwen%2027B%20%C2%B7%20local&style=for-the-badge&color=615CED&labelColor=1f2328&cacheSeconds=1800)

![Pi-hole](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgist.githubusercontent.com%2FAshokkSS%2F87bf80d7dfbec0d1d7d1ad94b6ac32e5%2Fraw%2Fhomelab-stats.json&query=%24.pihole&label=Pi-hole&style=for-the-badge&color=96060C&labelColor=1f2328&cacheSeconds=1800&logo=pihole&logoColor=white) ![Block list](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgist.githubusercontent.com%2FAshokkSS%2F87bf80d7dfbec0d1d7d1ad94b6ac32e5%2Fraw%2Fhomelab-stats.json&query=%24.blocklist&label=Block%20list&style=for-the-badge&color=5D0A0D&labelColor=1f2328&cacheSeconds=1800&logo=pihole&logoColor=white) ![Photos self-hosted](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgist.githubusercontent.com%2FAshokkSS%2F87bf80d7dfbec0d1d7d1ad94b6ac32e5%2Fraw%2Fhomelab-stats.json&query=%24.photos&label=Photos%20self-hosted&style=for-the-badge&color=4250AF&labelColor=1f2328&cacheSeconds=1800&logo=immich&logoColor=white)

![Home server up](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgist.githubusercontent.com%2FAshokkSS%2F87bf80d7dfbec0d1d7d1ad94b6ac32e5%2Fraw%2Fhomelab-stats.json&query=%24.uptime&label=Home%20server%20up&style=for-the-badge&color=A81D33&labelColor=1f2328&cacheSeconds=1800&logo=debian&logoColor=white) ![Lexi mail triage](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgist.githubusercontent.com%2FAshokkSS%2F87bf80d7dfbec0d1d7d1ad94b6ac32e5%2Fraw%2Fhomelab-stats.json&query=%24.mail&label=Lexi%20mail%20triage&style=for-the-badge&color=EA4335&labelColor=1f2328&cacheSeconds=1800&logo=gmail&logoColor=white) ![Data-broker removals](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgist.githubusercontent.com%2FAshokkSS%2F87bf80d7dfbec0d1d7d1ad94b6ac32e5%2Fraw%2Fhomelab-stats.json&query=%24.privacy&label=Data-broker%20removals&style=for-the-badge&color=2E7D32&labelColor=1f2328&cacheSeconds=1800)

![updated](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgist.githubusercontent.com%2FAshokkSS%2F87bf80d7dfbec0d1d7d1ad94b6ac32e5%2Fraw%2Fhomelab-stats.json&query=%24.updated&label=updated&style=flat-square&color=30363d&labelColor=1f2328&cacheSeconds=1800)

<sub>Pulled live by the badges from a stats file Lexi, my local AI assistant, refreshes every 30 minutes. Counts only, nothing personal.</sub>

</div>
<!-- stats:end -->

Everything I build, and **how I build it with AI**. That includes a self-hosted photo server, a Home Assistant setup with an Apple Home video doorbell, private AI on a Mac mini, an iPhone + Apple Watch app, and an autonomous trading engine. My workflow is a two-agent process: Claude Code builds, Codex reviews, and substantial changes go back and forth until Codex approves.

This repo holds the write-ups and one tool that's safe to share. The source code for each project is in private repos.

**Start here → [How I build with AI](docs/ai-development.md)**: the process, the numbers, and the custom skills and tools behind it.

```mermaid
flowchart LR
  subgraph Mac["Mac mini (M5 Pro, 24 GB)"]
    CC[Claude Code<br/>main agent] <--> CX[Codex<br/>reviewer]
    LX[Lexi<br/>background assistant]
    LM[Local models<br/>Gemma 12B · Qwen 4 35B-A3B]
    OB[(Obsidian vault<br/>shared memory)]
    CC --- OB
    CX --- OB
    LX --- LM
    LX --- OB
  end
  subgraph Server["Home server (old PC, Debian 13)"]
    IM[Immich<br/>photos]
    SMB[Samba share]
    SM[SMART alerts]
    PH[Pi-hole]
    HL[Homelable<br/>network map]
  end
  subgraph HA["Home Assistant (Raspberry Pi)"]
    DB[Nest doorbell → go2rtc → HomeKit]
    AU[Automations & dashboards]
  end
  Phone((Phone)) -- Tailscale --> IM
  SM -- ntfy push --> Phone
  LX -- nightly backup + updates --> HA
  DB -- Apple Home alerts --> Phone
```

## Projects
| Project | What it is | Built with |
|---|---|---|
| [Newsflow](docs/projects/newsflow.md) | An autonomous news and price-action trading engine with nightly AI-agent reviews | Python, FastAPI, Postgres, Railway · ~480 tests |
| [Cut](docs/projects/cut-tracker.md) | An iPhone + Apple Watch training and diet tracker, offline-first, with an AI coach | Swift, SwiftUI, SwiftData, WatchConnectivity · ~160 tests |
| [mac-assistant / Lexi](docs/projects/mac-assistant.md) | A local-AI Mac assistant: file Q&A, auto-filing, mail triage, health jobs, live-service alerts, storage cleaner | Python, launchd, Ollama, llama.cpp, Swift · 524 tests |
| [Local AI](docs/local-ai.md) | A 12B model and a 35B mixture-of-experts model on 24 GB, chosen by a seven-build benchmark: an idle-time switcher, and a model swapper for coding agents | llama.cpp, Ollama, MTP speculative decoding |
| [Home server](docs/homeserver.md) | An old PC turned into a Debian + Docker server replacing Google Photos | Debian, Docker Compose, Immich, Pi-hole, Tailscale |
| [Home Assistant](docs/home-assistant.md) | A WebRTC-only Nest doorbell made into a native Apple Home video doorbell, and a tappable house picture that switches lights | HA, go2rtc (patched), HomeKit, YAML templates |
| [OrderManager](docs/projects/ordermanager.md) | A multi-user web app that tracks online orders from mailbox emails and carrier tracking | Python, Flask, Postgres, HTMX, Railway · 672 tests |
| [Trackers research](docs/projects/trackers-research.md) | A parcel-tracking client and browser-telemetry research | Python, Node, HAR analysis via MCP · 232 tests |
| [Cashback extension](docs/projects/cs-extension.md) | A Chrome extension that routes shopping trips through cashback links automatically | Manifest V3 · 24 tests |
| [RimZ rooms](docs/projects/rimz-rooms.md) | One window showing every AI agent at work, live: Claude, Codex, the local model and unattended runs | RimZ (patched), tmux, Ghostty, Python |
| [Agent workflow](docs/agent-workflow.md) and [dotfiles](docs/projects/dotfiles.md) | The Claude Code + Codex setup, shared skills, and the Mac setup | Skills, MCP, Obsidian |
| [Lexi in detail](docs/lexi.md) | The background jobs: HA health, Mac health, storage cleaner | — |

## Technical skills by project
Click a project to expand it.

<details>
<summary><b>Newsflow</b>: autonomous trading engine (Python · FastAPI · Postgres · Railway)</summary>

- **Event-driven architecture:** parsers and an LLM classifier produce signals, which feed two independent engines, then a confluence and risk layer, then broker execution, then a position monitor.
- **LLM in production:** classifying unstructured headlines into category, direction and confidence, alongside deterministic "surprise vs forecast" parsing of economic releases.
- **Market-structure algorithms:** fair value gaps, changes of character, breaks of structure, order blocks and VWAP, plus session gating and position sizing.
- **Data engineering:** Postgres schema for trades, signals, messages and an execution audit; retention and cost control (a 1.4 GB log retired after audit).
- **Production safety:** a read-only DB role for analysis, kill switches, restart and duplicate-order audits, and paused cohorts instead of deleted strategies.
- **Agentic operations:** a nightly autonomous review → change pipeline with a change budget (1 per run, ≥2 trading days apart), a watchdog, commit trailers, and before/after replays.
- **Testing:** ~480 tests, backtests and replay-based validation of strategy changes.
</details>

<details>
<summary><b>Cut</b>: iPhone + Apple Watch app (Swift · SwiftUI · SwiftData · WatchConnectivity)</summary>

- **Native multi-device app:** SwiftUI on iOS and watchOS, SwiftData persistence, project generated with XcodeGen.
- **Distributed-systems thinking on a small scale:** phone ↔ watch sync as an outbox with sequence numbers and acks, idempotent processing, and a single completion predicate so post-workout work runs exactly once.
- **Domain modelling:** routine snapshots, exercise swaps and chains, retired slots, and undo guards, all written as pure, testable functions.
- **Offline-first:** everything works without signal, and AI jobs queue and are checked against stale results before they're applied.
- **AI features:** a post-workout review and chat, and photo-based exercise identification with swap suggestions, with byte budgets for prompts.
- **Integrations:** barcode lookup through Open Food Facts, and backup/restore.
- **Testing:** ~160 tests; the shared core compiles as a Swift package on macOS, so it's tested without simulators.
</details>

<details>
<summary><b>mac-assistant / Lexi</b>: local-AI Mac assistant (Python · launchd · Ollama · llama.cpp · Swift)</summary>

- **LLM tool calling:** a fixed tool set (Spotlight search, file read, move with consent), plus system prompts tuned so small models use their tools.
- **Concurrency and resource management:** the heavy/light model supervisor uses file locks and demand registration, a 0.1 s preemption thread, and monitoring of memory pressure, job progress, temperature and idle time (IOKit `HIDIdleTime`). It preempts in about 1.5 s, and makes room by politely closing an opt-in list of apps (`NSRunningApplication`, no Automation permission).
- **macOS systems work:** launchd agents, Full Disk Access and Local Network permission quirks, a notifier written in Swift (UserNotifications with link opening on click), and an island/notch status integration.
- **Secure local web UI:** a single-use token path, an exact Host check, Origin plus nonce checks on POST, a strict CSP, a pipe-based URL hand-off and expiry.
- **Defensive file operations:** device and inode re-checks, symlink and mount detection, and "fail closed" when the owning app might be running.
- **Home Assistant over WebSocket and REST:** nightly backups, safe-order updates and alert de-duplication.
- **Email triage pipeline:** IMAP polling with crash-safe cursors, rules before a local LLM, DMARC and lookalike checks against phishing, at-least-once delivery with per-channel retries, and replay validation on real mail before launch.
- **Privacy-safe automation:** a GDPR request sender with template re-render checks, a recipient allowlist, an atomic send ledger and authenticated reply matching.
- **Production monitoring:** live-service probes with consecutive-failure thresholds, reminder and recovery alerts, escalation when the monitor itself can't see, retried delivery, and a state file that survives corruption.
- **Testing:** 524 tests, with side-effecting calls guarded and a tracer that proves no test touches the live assistant.
</details>

<details>
<summary><b>Local AI</b>: on-device models on 24 GB (llama.cpp · Ollama · GGUF)</summary>

- **Model selection under hard memory limits:** weights plus KV-cache budgeting, and choosing quantisation (IQ3_M vs IQ4_XS) by measured quality and speed.
- **Inference tuning:** one-change-at-a-time tuning of a mixture-of-experts model from 62 to 80 tok/s: MTP speculative decoding with a re-quantised draft head, a lazily loaded lookup table kept on the SSD, KV-cache quantisation and batch sizes, with swapping runs excluded.
- **Serving:** OpenAI-compatible llama-server endpoints used by aider and by the assistant.
- **Resource-aware serving:** one endpoint that swaps between a 35B mixture-of-experts model and a 12B model by measured memory headroom, with stop rules tuned from recorded pressure and swap data.
- **Evaluation:** 3-bit vs 2-bit on a real multi-turn task, three models on the same agent task, five automatically checked mock coding tasks comparing the 27B and 12B on correctness, time and malformed tool calls, and a seven-build benchmark with repeated, hidden-checked bug fixes from symptom-only briefs, reviewed by Codex.
</details>

<details>
<summary><b>Home server</b>: self-hosted photos and files (Debian · Docker Compose · Immich · Tailscale)</summary>

- **Linux administration:** a headless Debian install, key-only SSH hardening, a sudoers drop-in, a firewall, unattended upgrades and mDNS.
- **Storage engineering:** partitioning by disk serial, ext4, fstab with `nofail`, and online partition growth (`resizepart` + `resize2fs`).
- **Data recovery:** NTFS with Windows Fast Startup locks, `ntfscat` recovery of damaged compressed runs, and integrity verification by count, bytes and rsync dry run.
- **Containers:** Immich (server, ML, Postgres with vector search, Valkey), compose overrides and an external library mounted read-only.
- **Automation through APIs:** Immich REST scripts, systemd user timers, and a SMART monitor with push alerts.
- **Config as code:** a git repo per server with a deploy key, and secrets kept out of git.
- **Verified hand-offs:** a forced-command SSH receiver that decodes and hashes each camera clip before the cloud copy may be deleted.
- **Container hardening and safe updates:** dropped Linux capabilities, a firewalled Docker bridge, read-only mounts, digest-recorded rollbacks and validated SQLite snapshots. Services moved here from the Mac to free its memory for the local AI.
</details>

<details>
<summary><b>Home Assistant</b>: Apple Home video doorbell (HA · go2rtc · HomeKit · Jinja/YAML)</summary>

- **Protocol bridging:** a WebRTC-only Nest stream restreamed to RTSP for HomeKit, and the event-driven Nest Device Access / Pub/Sub API.
- **Upstream debugging in Go:** found and patched a go2rtc WebRTC receiver bug where the first viewer got an empty track, and shipped it as a local add-on.
- **State machines in templates:** trigger-based template sensors with a quiet period, source arbitration (doorbell vs Blink while charging) and attributes used as state.
- **Media pipelines:** ffmpeg stills and GIFs, stream warm-up, and handling a low-resolution first IDR frame.
- **Custom Lovelace card (vanilla JS, SVG):** an interactive house picture with optimistic light control, per-light request ordering, robust touch gestures, container queries and accessibility, plus image layers built with Pillow.
- **Video from an archive:** motion excerpts cut from archived camera clips with ffmpeg stream copy, a measured clock offset, and signed media links in a custom card.
- **Small on-device vision models:** NumPy-only classifiers trained on hand-checked camera footage, scored on days they hadn't seen, that tell the cars apart and stop headlights raising alerts.
- **Front-end theming:** a custom theme with card-mod, translucent cards and backdrop blur.
- **Ops:** export through an allowlist with automatic redaction, and nightly backups with safe-order updates.
</details>

<details>
<summary><b>OrderManager</b>: order tracking from email (Python · Flask · SQLAlchemy · Postgres · HTMX)</summary>

- **Parsing messy input:** one parser per retailer behind a registry, pinned by golden-file tests on real email layouts.
- **Multi-user web security:** per-user scoping, encrypted mailbox credentials, CSRF, an enforced CSP, sign-in throttling and CSV formula escaping.
- **Concurrency:** independent pollers with leases, row locks on status changes, and versioned orders for cheap live refresh.
- **API integration:** a second mail source through a hosted inbox API: tasks are sent, then their results collected on a later pass, under time budgets and fair per-user scheduling.
- **CI/CD:** tests and headless browser checks gate the deploy image, and pushes are scanned for secrets. 672 tests.
- **Cloud + local AI:** tests and a bug fix were delegated to a local 27B model under Claude's brief and review, with Codex approving before commit.
</details>

<details>
<summary><b>Trackers research</b>: browser-telemetry reverse engineering (Python · Node · MCP)</summary>

- **JavaScript deobfuscation:** a reproducible build-and-self-test pipeline that turns an obfuscated script into readable code.
- **Protocol analysis:** HAR capture and diffing, with traffic queried by agents through an MCP-connected capture tool.
- **Byte-exact re-implementation** of a client-side encoder, checked against recorded samples.
- **Testing discipline:** 232 offline tests (as reported by the repo), with live checks opt-in and separate. Evidence (captures and reports) is kept apart from conclusions.
- **Deployment:** a containerised service on Railway.
</details>

<details>
<summary><b>Cashback extension</b>: Chrome MV3 (JavaScript)</summary>

- **Manifest V3 architecture:** a service worker, top-frame isolated content scripts and a popup, with a message-passing boundary that page scripts can't use.
- **State machine design:** activation, redirects, cookie confirmation and return to the product, with stall detection, suppression windows and recovery.
- **Privacy engineering:** `storage.local` vs `storage.session`, and a diagnostics log that records only allowlisted fields.
- **Testing:** 24 node tests around URL matching (lookalike hosts, credentials, HTTPS-only) and flow logic.
</details>

<details>
<summary><b>Agent skills and workflow</b>: Claude Code + Codex (agent engineering)</summary>

- **Multi-agent orchestration:** a persistent Claude ↔ Codex dialogue with session resume, read-only sandboxing, and live logs to Obsidian; plus delegation of narrow tasks to a local 27B model in isolated worktrees, checked and reviewed before anything is applied.
- **Skill authoring:** reusable SKILL.md playbooks shared by two agents through symlinks, plus project-specific operating procedures (status, audits, reviews, change pipeline).
- **Agent safety:** consent gates, treating untrusted content as data, least-privilege credentials, and secret-gated publishing (gitleaks over tree and history).
- **Publishing gate:** this showcase updates itself after each push, but only through a fail-closed check of every outgoing file version, path, message and author, with 23 adversarial tests.
- **Context engineering:** shared memory in Obsidian, ready-to-paste handover prompts, and HAR trimming for model context.
- **Review process:** design reviews and code reviews repeated until approval, with regression tests for each finding.
</details>

<details>
<summary><b>RimZ rooms</b>: an agent control room (tmux · Python · Rust patches)</summary>

- **Observability for agents:** live views built from Claude Code, Codex and local-model session logs, a model-call journal, Git and launchd, all read-only.
- **Upstream patching:** small changes to an open-source Rust dashboard (a local model shows up like a hosted one; per-provider sidebar pets), kept as a patch series on a pinned upstream commit.
- **Terminal UI:** truecolor views, a shared theme across RimZ, Ghostty and tmux, and a one-window, three-room layout.
</details>

<details>
<summary><b>dotfiles</b>: reproducible Mac setup (zsh · Homebrew · Amethyst)</summary>

- A Brewfile-driven machine rebuild (formulae, casks, VS Code extensions, App Store apps).
- A shell toolchain (Starship, eza, bat, zoxide, fzf) and tiling window management.
- Agent configuration versioned alongside, with machine-specific paths and hashes stripped out.
</details>

## Tool you can use (MIT)
- [`tools/har-trim`](tools/har-trim): shrinks a browser `.har` capture down to just the API calls so it fits in an LLM's context. It redacts common secrets (auth headers, cookies, token/key/password fields, emails) on a best-effort basis, so review the output before sharing it.

The agent skills described here (`agent-dialogue`, `obsidian-vault` and the project skills) are private. This repo describes what they do, not their source.

## Principles
- **Consent before side effects.** Sending messages, deleting user files and publishing all wait for an explicit yes. Routine maintenance the user has opted into (backups, updates) runs on a schedule.
- **Keep secrets out of git.** Configs use placeholders or `!secret`, and each repo gets a secret scan (gitleaks, whole history) before it's pushed.
- **Local where it matters.** Always-on and background jobs run on local models. The cloud agents do the hard reasoning, and they see what they're given in a session plus whatever they read through their tools.
