# Trackers: parcel tracking and browser-telemetry research

*Private repo. Python, JavaScript/Node, Docker, Railway.*

The goal: a lightweight parcel-tracking client that works without driving a full browser. Large carrier sites protect their tracking APIs with client-side bot-detection scripts, so the project became a study of how those scripts collect browser telemetry and how a non-browser client is classified.

## What the research involved
- **Capture and diff:** recording real browser sessions (HAR files) and analysing them with an HTTP-capture tool driven through an MCP server, so agents can query traffic directly.
- **Deobfuscation:** rebuilding a heavily obfuscated script into readable code with a reproducible build-and-self-test pipeline, and documenting each telemetry field it collects.
- **Re-implementation and verification:** re-implementing the encoding byte for byte against recorded samples, with **232 offline tests** and opt-in live checks kept separate.
- **Tooling:** [`har-trim`](../../tools/har-trim) came out of this project, to turn multi-megabyte captures into something a model can read.

Implementation details, captures and site-specific findings stay private.

## What it shows
Long-form reverse-engineering with AI agents: keeping evidence (captures, reports, checkpoints) separate from conclusions, reproducible builds of derived artefacts, and offline test suites that pin down behaviour before anything touches a live site.
