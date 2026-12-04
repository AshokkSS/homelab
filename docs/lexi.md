# Lexi: a background assistant for the Mac

Lexi started as a voice assistant (wake word, Whisper, Kokoro TTS). In practice the useful part turned out to be **background work**, so that's where it went. It's Python (mostly standard library), launchd jobs and a small Swift notifier app.

## What it does
| Job | When | What |
|---|---|---|
| **HA health** | nightly | A full Home Assistant backup to the Mac, then safe-order updates. It only notifies on problems. |
| **Mac health** | every few minutes | Samples CPU, GPU, memory pressure, swap, disk and heat. It alerts on sustained drains or leaks (at most once every 6 h) and writes a daily report to the vault. |
| **Storage cleaner** | daily | Finds reclaimable space (tool caches, Xcode data, unused models, old installers). It shows a local review page with nothing pre-ticked, and nothing is deleted until you tick items and press one button. |
| **Heavy model switcher** | idle time | Runs queued jobs on the 27B local model only while the Mac is idle (see [Local AI](local-ai.md)). |
| **Home control** | on demand | Turns plain-English requests into Home Assistant actions chosen from a fixed list. Alarms are status-only. |

## Storage cleaner safety
- Everything runs through each tool's own cleaner where one exists (`brew cleanup`, `uv cache prune`, `xcrun simctl erase`…).
- Right before acting it checks that each item hasn't changed since the scan and that the app it belongs to isn't running. If anything is unclear, it doesn't act.
- The review page is local-only, single-use and short-lived.
- Big or ambiguous items (Docker data, model files, app caches) get a "Reveal in Finder" button only.

## Design rules
- Confirm before anything outward-facing. Message drafts are read back and need an explicit "send it".
- Incoming messages and scraped pages are untrusted input to the model.
- The bigger features went through the design review → build → Codex review loop until it was approved.
