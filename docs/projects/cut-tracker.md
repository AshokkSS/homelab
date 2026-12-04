# Cut: an iPhone and Apple Watch training and diet tracker

*Private repo. Swift, SwiftUI, SwiftData, WatchConnectivity, XcodeGen.*

A personal app for a fat-loss phase, built from a PDF training and diet plan: workouts per weekday, calorie and macro targets, daily tasks, weight and progress photos.

## Features
- **Workouts:** log weight, reps and sets. The workout is *suggested* rather than fixed to the day. Weights are typed (not 48 taps on a stepper), and you can swap or add an exercise mid-workout by name or **by photo** ("is this the same machine?").
- **Apple Watch:** shows the current exercise and set with a rest timer, and logs sets from the wrist.
- **Food:** tick planned meals item by item, move food between meals, and see macros against target. **Scan a barcode** (or type it) to look the product up on Open Food Facts, with saved foods remembered.
- **AI coach:** a post-workout review and chat focused on the plan's goals, plus a photo check of an exercise with swap suggestions.
- **Offline-first:** the gym has no signal. Everything works offline, and AI jobs queue until there's a connection.
- **Backup/restore**, a weight graph and progress photos.

## How it was built
- **Design first:** `DESIGN.md` went through four Codex review rounds before any code. Later feature sets (revisions 7–7d) went through four more.
- The design covers the hard parts explicitly:
  - **Phone ↔ watch sync** as an outbox with sequence numbers and acks, so no set is lost when the watch is out of range.
  - A single rule for which set slot comes next after swaps, retired exercises and undo.
  - One completion rule for a workout, so post-workout processing runs exactly once.
  - Byte limits for AI chat, and guards so a stale AI answer can't overwrite newer edits.
- **Built overnight, autonomously.** The core logic, data layer, every screen, the watch app and backup/restore were built in one session. Each slice was approved by Codex, with a `PROGRESS.md` handover by morning.
- **~160 tests.** The shared logic compiles as a Swift package on macOS, so it's tested without a simulator. Real gym feedback after the first session led to another feature round, which Codex approved after 5 rounds.
- **Constraints respected:** a free Apple developer team (no HealthKit, App Groups or iCloud), installed straight from Xcode.

## What it shows
A native, two-device app with an offline sync protocol designed for correctness first, built by an AI agent working autonomously within a reviewed design.
