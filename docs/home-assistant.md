# Home Assistant

HA OS on a Raspberry Pi. It runs Nest, Blink, Hive, Aqara, Sonoff, Yeelight and Spotify, and exposes chosen devices to Apple Home and Alexa.

## A Nest doorbell as a native Apple Home video doorbell
Nest battery doorbells only stream over WebRTC, which HomeKit can't use. The pipeline:

```mermaid
flowchart LR
  N[Nest doorbell<br/>WebRTC] --> G[go2rtc add-on<br/>patched] --> R[Generic camera<br/>local RTSP] --> HK[HomeKit accessory<br/>video + ring + motion] --> H[Apple Home<br/>notifications]
  N -- ring / motion events --> T[Template sensors]
  B[Blink camera] -- motion while doorbell charges --> T
  T --> HK
  T --> S[Snapshot + GIF scripts] --> P[Android push<br/>for a non-Apple phone]
```

- **go2rtc patch:** the first viewer of a Nest stream sometimes got an empty video track, because the WebRTC receiver was bound to a codec Nest never sent. A ~25-line fix retargets the unused receiver to the codec actually received. It runs as a local add-on built from the official image.
- **Picture-aware motion:** the Home app's motion alert waits up to about 30 s for a fresh Blink picture before firing, so the notification shows *what* moved.
- **Fallback while charging:** while the doorbell is off charging, Blink motion takes over. An Alexa routine makes it instant instead of HA's 5-minute Blink poll.
- **No double alerts:** a 2-minute quiet period after any alert or ring, held in the template sensor's own attributes.
- **Battery friendly:** dashboards show the live stream only for 30 s after a ring, and a still picture the rest of the time.
- **Snapshots:** a shell script holds the stream open briefly so the Home app joins a warm stream, and saves the first full-resolution frame (Nest starts at a low resolution).

## Glasshouse theme
A custom dark and light theme: a CSS-gradient backdrop, translucent cards with backdrop blur (card-mod), a green accent and pastel "on" states, styled for Mushroom and Bubble cards.

## Keeping it healthy
Every night, a job on the Mac (see [Lexi](lexi.md)):
1. Takes a full HA backup, copies it to the Mac (keeping 5) and checks its size.
2. Installs updates in a safe order: add-ons and integrations first, the OS last. New x.y.0 releases are held for a few days. Updates HA refuses (e.g. marketplace warnings) are reported and skipped.
3. Sends a notification only for problems: something newly offline, a low battery, low disk, or a Supervisor issue.

## Config as code
The YAML, dashboards (exported from `.storage`), shell scripts and add-on live in a private repo. A pull script copies an explicit allowlist over SSH, swaps inline credentials for `!secret` references or placeholders, and runs a secret scan before anything is committed.
