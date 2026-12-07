# Lexi: a background assistant for the Mac

Lexi started as a voice assistant (wake word, Whisper, Kokoro TTS). In practice the useful part turned out to be **background work**, so that's where it went. It's Python (mostly standard library), launchd jobs and a small Swift notifier app.

## What it does
| Job | When | What |
|---|---|---|
| **HA health** | nightly | A full Home Assistant backup to the Mac, then safe-order updates. It only notifies on problems. |
| **Mac health** | every few minutes | Samples CPU, GPU, memory pressure, swap, disk and heat. It alerts on sustained drains or leaks (at most once every 6 h) and writes a daily report to the vault. |
| **Service watch** | every 10 min | Checks that the live services I run are actually working, not just that their tests pass: the trading engine's broker connection during market hours (with the reason from the host's logs when it's down), the order-tracking web app and the TV bridge. It alerts the Mac and phone after two failed readings, reminds every 6 h, announces recovery, alerts if it can't check for an hour, and retries alerts that fail to send. It was added after an expired broker token stopped the trading engine for five days and nothing said so. |
| **Storage cleaner** | daily | Finds reclaimable space (tool caches, Xcode data, unused models, old installers). It shows a local review page with nothing pre-ticked, and nothing is deleted until you tick items and press one button. |
| **Heavy model switcher** | while I'm away | Runs queued jobs on the heavy local model, Qwen 4 35B-A3B (see [Local AI](local-ai.md)). Before it starts, it closes its own browser and a short opt-in list of apps politely, never forcing anything, and leaves music or a call alone. |
| **Mail watcher** | every 30 s | Pushes mail that needs me now to the Mac and phone, and collects the rest into an evening digest. |
| **Pi-hole watcher** | every 15 min, plus nightly | Flags domains the home DNS blocker shouldn't block. |
| **Data-removal requests** | nightly | Sends GDPR erasure requests to data brokers through a guarded sender, and reads authenticated replies. |
| **Tidying** | always | Closes its own browser after 10 unused minutes, and restarts a leaky macOS helper when it passes a memory cap (it reached 2 GB). |
| **Home control** | on demand | Turns plain-English requests into Home Assistant actions chosen from a fixed list. Alarms are status-only. |

## Storage cleaner safety
- Everything runs through each tool's own cleaner where one exists (`brew cleanup`, `uv cache prune`, `xcrun simctl erase`…).
- Right before acting it checks that each item hasn't changed since the scan and that the app it belongs to isn't running. If anything is unclear, it doesn't act.
- The review page is local-only, single-use and short-lived.
- Big or ambiguous items (Docker data, model files, app caches) get a "Reveal in Finder" button only.

## Design rules
- Confirm before anything outward-facing. Message drafts are read back and need an explicit "send it".
- Incoming messages and scraped pages are untrusted input to the model.
- Every model call is journaled locally: which job asked, which model, a short capped preview of the question and answer, tokens and time. The journal is a private, size-capped file, and a terminal dashboard shows it live, so it's always visible what the assistant is asking AI and why.
- The bigger features went through the design review → build → Codex review loop until it was approved.
