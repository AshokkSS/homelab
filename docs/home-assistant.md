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

## The Blink camera in Apple Home too
Blink doesn't support Apple Home, so its always-on live view is offered as a second camera next to the doorbell, in full 1080p with sound. The video is passed through without re-encoding, which keeps the load on the Raspberry Pi low.
- **Surviving the camera's restarts:** each Blink session is ended after about five minutes so its recording is kept, which would have closed the Home app's picture too. A test showed the video tool's own reconnect option did nothing for this kind of stream, so the relay now keeps one connection open and carries on into the next session.

## Front door alerts on the phone
The Blink camera now runs an always-on live view, so it became the only source of motion alerts, and the battery Nest doorbell streams only when someone rings.
- **Live video inside the notification:** iPhone alerts carry the camera, so a long-press plays it live without opening the app (Blink on motion, the doorbell restream on a ring). Tapping opens a full-screen live page in Home Assistant.
- **A 404 traced to the iOS app:** alert pictures failed to load because the companion app adds a relative attachment URL as a path, escaping the `?` of a cache-busting query into `%3F`. Dropping the query on iPhone alerts fixed it; Android keeps it.
- **Ring alerts swap in the doorbell's picture:** the alert goes out at once with the Blink picture, then quietly replaces it with the doorbell's ring snapshot. Each snapshot is tied to its own ring through a template sensor, so a snapshot that finishes early, or a second press, can't mix up pictures.
- **Nothing wakes the doorbell except a ring:** motion snapshots, the GIF clip, timed health checks and the wall display's motion view were moved to Blink. When the doorbell is in Blink fallback, the next ring checks it and switches back.
- Codex reviewed it over three rounds before it was committed.

## A live view that copes with a bad signal
Tapping an alert could open a black screen when the phone's signal was poor. The live page now has its own player, which leaves decoding to the phone and looks after everything around it.
- **A picture first, then video:** a recent still appears in about 0.1 s, while video takes a few seconds because the camera only sends a complete picture every four. If video stalls or can't get through, stills carry on about once a second.
- **Knowing whose fault it is:** the server says whether the camera is sending, so the page waits out a camera restart but rebuilds a connection that has failed or gone silent.
- **Measured before changing:** joining the Pi's already-open copy of the doorbell stream looked like an obvious shortcut. Timing it showed it was slower than connecting directly, so it wasn't used.
- **Gentle on the battery doorbell:** after a ring, that ring's photo is shown with its time while the doorbell wakes. The page makes a few spaced-out attempts, then waits for a tap.
- **Tested against failure:** no signal, blocked video, a silent connection, a dropped stream and a camera restart were each simulated in the browser. That caught a request that could have waited forever. Each real opening is logged, so a slow one can be explained later.

## Alerts for people and cars, not headlights
The live view's motion check only saw that the picture had changed, so passing headlights could alert everyone. All 460 archived motion clips were reviewed by eye to find the causes, and a second step now checks *what* moved before an alert goes out.
- **Most false alerts were light:** headlights sweeping the paving, light spilling from the hall, and a subtler one, the after-glow. A beam was absorbed into the "empty scene" reference, so the paving going dark again counted as movement.
- **A small model, not a big one:** a linear classifier on edge directions, brightness change and recent movement around the changed area. It needs only NumPy and runs on the Raspberry Pi.
- **Measured on unseen days:** each day was scored by weights that hadn't seen it. 75 of 417 triggers no longer alert, most of them only light.
- **Tested as shipped:** the clips were decoded with the live system's own video settings and replayed through the code that was deployed.

## The wall tablet answers the door
When the camera sees someone, or the bell rings, the wall tablet leaves its dashboard for a live page with the camera's picture and sound and a hold-to-talk button, then goes back by itself.
- **One microphone path for both views:** talking goes through the camera's own two-way audio, so it works the same whether movement or the bell opened the page.
- **Listening before asking:** the automation first waits for the tablet's "page opened" event and only then tells it to navigate. The earlier order could miss a fast reply.

## What the car charger uses, without a meter on it
The charger has no meter of its own, so its share is worked out from the whole house's live reading: a charge adds one large, steady load that nothing else in the house holds for long. It is shown as today's figure and a day-by-day graph. Past days were filled in from existing history, and the calculation has its own tests.

## Interactive house card
The main dashboard card is a painted picture of the house, by day or by night from the sun's position. Each lit room is a separate overlay layer, generated with Python/Pillow from pixel-aligned "lights on" and "lights off" renders using a soft difference mask.
- **Tap a window to switch that room's light.** The picture changes at once (optimistic UI). Home Assistant's report only replaces the wish once it is newer than the state the request was sent against. There is one request in flight per light, the latest tap wins, and a stalled request times out instead of blocking.
- **Hold a window** for the light's full controls. Gestures are tracked across the whole window, so a drag, a second finger or sliding off the window cancels the press. Windows are also reachable by keyboard.
- **The loft glow takes the RGB light's colour** through an SVG colour matrix, with a row of colour chips. A container query keeps the chips off every window at any card width.
- **The front door is drawn open** while its contact sensor is open, and the cars on the drive come from the Blink driveway detection. Spots for the Blink camera and the doorbell open their views and pulse on motion or a ring.
- Codex reviewed it over five rounds. It is covered by 80 checks in the browser against a Home Assistant-like fake.

## Knowing which car is on the drive
The house card draws each family car where it is parked. A small recogniser, trained on 3,321 frames from the camera's own recordings and checked by eye, replaced colour and before/after rules as the first judge.
- **The labels were the bug.** An AI vision check was correcting the card, and measuring where the car really was showed that the check had one parking spot wrong. Its saved answers were relabelled before anything was trained on them.
- **Seeing a dark car in the dark:** behind a bigger car at night, one car is only a faint bump of roof. Comparing outline directions within each small neighbourhood makes that edge count as much as a floodlit one.
- **Measured on unseen days:** each day was scored by weights that hadn't seen it. The hardest spot went from 73% right by day and 65% at night to 99.5% and 98.3%.
- **It knows what it doesn't know:** a scene unlike its training pictures goes to the older rules, which must then agree for ten minutes. Replaying whole days through the full detector caught a "stuck" fault before it went live.
- **Fast when it's sure, slow when it isn't:** the card used to wait minutes before believing a change. Now ten seconds of very confident, matching answers is enough, and anything less certain still takes the slow route. Replaying 217 motion clips through the old and new code on a virtual clock cut the typical delay from 190 s to 24 s, with the same final answer on every clip.
- It needs only NumPy and runs on the Raspberry Pi.

## Recent motion under the camera view
The Blink camera's live view now lists recent motion underneath it, like the Blink app: events grouped by day, the newest as a large tile, each with a picture, the time and how long it lasted. Tapping one opens a full-screen player for a short video of just that motion, with Older/Newer buttons, and the open player updates itself when a video arrives.
- **Video is cut from the clip archive, not re-recorded.** When the archive downloads a Blink clip, any motion it covers is cut out with ffmpeg (stream copy, a few seconds either side). The camera's motion timestamps run about 9 s behind the clip's own clock, so the cut corrects for that offset, measured against a known car arrival.
- **Honest states:** a tile says "Live" while motion is ongoing, "Saving" while the clip hasn't arrived, and "No video" when the motion fell in one of the short gaps between Blink's recordings. While a motion event waits for its video, the archive checks Blink every minute instead of every five, so videos land a few minutes sooner.
- **Every clip, streamed from the server:** a row of days lists everything in the [home server's clip archive](homeserver.md#camera-clip-archive), which keeps a year. Home Assistant passes lists, pictures and video on from a small read-only service as they arrive, with seeking, so nothing is saved on the Pi and it needs no extra way in from outside. A new clip leaves the Pi once the server has a verified copy. Media links are signed, so only signed-in users can open them. Cutting runs in one bounded background queue, so it can never hold up the archive or fill the Pi's memory.
- **Safe mode switching for the archive's delete mode:** switching deletes off takes effect at once, even mid-delete, and a single writer makes sure the newest mode request is what ends up on disk, so a restart can't bring back a switched-off delete mode.
- Codex reviewed it over eight rounds; each fix has a test shown to fail without it, alongside a real-clip cut and browser checks against a Home Assistant-like fake.

## Glasshouse theme
A custom dark and light theme: a CSS-gradient backdrop, translucent cards with backdrop blur (card-mod), a green accent and pastel "on" states, styled for Mushroom and Bubble cards.

## Keeping it healthy
Every night, a job on the Mac (see [Lexi](lexi.md)):
1. Takes a full HA backup, copies it to the Mac (keeping 5) and checks its size.
2. Installs updates in a safe order: add-ons and integrations first, the OS last. New x.y.0 releases are held for a few days. Updates HA refuses (e.g. marketplace warnings) are reported and skipped.
3. Sends a notification only for problems: something newly offline, a low battery, low disk, or a Supervisor issue.

## Config as code
The YAML, dashboards (exported from `.storage`), shell scripts and add-on live in a private repo. A pull script copies an explicit allowlist over SSH, swaps inline credentials for `!secret` references or placeholders, and runs a secret scan before anything is committed.
