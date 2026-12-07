# RimZ rooms: an agent control room

*Private repo: `rimz-rooms`.*

![Three RimZ rooms side by side in one Ghostty window](../images/rimz-rooms.png)

One terminal window on the Mac mini shows every AI agent working on my projects, live. It's built on
[RimZ](https://github.com/rimio-ai/rimz), an open-source tmux dashboard for coding agents, with my own views,
theme and a small patch on top.

## The three rooms
- **lexi** (the Mac assistant's repo): Claude Code and Codex side by side, a live view of their latest
  review conversation (whether they talk through a shared notes thread, a plugin or a RimZ subagent), with
  each Codex verdict badged as approved or changes requested, next to the repo's uncommitted changes, a journal of every model call the assistant makes, and a
  panel of all its background jobs that can be switched on and off with a click.
- **general** (home folder): my own Claude Code and Codex sessions, plus a live view of the local Qwen model
  (context use, tokens per second, the tokens as they stream, and each tool step).
- **repos** (all projects): everything that runs without me: scheduled Claude and Codex reviews, local-model
  jobs, the project caretaker's checks, and the latest commits across every repo, marked pushed or not.

Each room's sidebar shows the agents as cards (status, model, context, cost) with usage limits for Claude,
Codex and the local model at the bottom.

## How it's built
- **Live views** are small Python 3.9 standard-library programs that tail the agents' own session logs
  (Claude Code, Codex, DeepSeek Harness), the assistant's model-call journal, Git, and launchd. They only read.
- **Codex reviews from inside a room:** Claude hands reviews to Codex as RimZ subagents, so each one runs in
  its own visible pane under Claude's card and its result comes back to Claude. The verdict badge is read
  only from Codex's final answer, never from its notes while it works.
- **Local model as a first-class agent:** a patch to RimZ makes the local Qwen model appear as a present,
  unmetered account, so its runs get the same live cards as Claude and Codex. A helper starts a local-model
  task in a tracked pane, which closes when the task ends.
- **One window, three rooms:** an outer tmux holds the three RimZ rooms as columns, since RimZ won't nest a
  room inside another tmux. A split mode opens them as separate windows instead.
- **Theme:** "Vice", a black and purple palette shared by RimZ, Ghostty, tmux and every view.
- **Per-provider pets:** a second small RimZ patch swaps the sidebar's pixel pet for Claude, Codex or Qwen
  while that agent's tab is open. The sprite sheets are generated from each logo by a Swift script.
- **One-command rebuild:** a setup script recreates all three rooms with their tabs in a fixed order, and
  names only the windows it created.
- **Reproducible:** the repo copies the live files with a sync script, keeps the RimZ patches as a series with their
  upstream base commit, and documents a restore on a new Mac.
