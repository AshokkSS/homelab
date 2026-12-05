# Local AI on a 24 GB Mac mini

## What runs where
| Role | Model | Runtime | Why |
|---|---|---|---|
| Always-on router and quick answers | Gemma 4 12B QAT (7.2 GB) | Ollama | Small enough to stay loaded next to normal apps, and it has vision. |
| Heavy jobs and private coding | Qwen3.8-27B "Fable" MTP, IQ2_M (12.1 GB), 32k context | llama.cpp | The strongest model that fits beside everyday apps. MTP speculative decoding gives about 22 tok/s on this Mac. Moved from 3-bit to 2-bit after measuring (below). |
| Main agent and reviewer | Claude Code + Codex | cloud | For hard, multi-step reasoning. |

## Memory budget
24 GB total. Measured with a browser and a terminal open, macOS and apps use about 9–10 GB, which leaves roughly 14 GB for a model and its KV cache. The 27B at 2-bit with a 32k context measured 14.0 GB resident; Gemma's 32k context costs only 0.2 GB more than 16k.

**3-bit vs 2-bit, same three-turn coding task (write and extend tests in a real repo):**

| | 27B 3-bit (14.5 GB) | 27B 2-bit (12.1 GB) |
|---|---|---|
| Finished | yes, 43 passing tests | yes, 31 passing tests |
| Time | 7.3 min | 4.7 min |
| Memory pressure at warning | 80% of the time | 39% of the time |
| Swapped to disk | 8.4 GB | 2.3 GB |

The 3-bit build did more, but kept the Mac at warning pressure and wrote four times as much swap, so the 2-bit build is the default. A 16k context was too small for an agent on a real repo (it ran out after reading a 400-line file), so both models now use 32k.

## The heavy/light switcher
The 27B model must never sit in memory while the Mac is in use. A small supervisor:
- Starts it only after **20 minutes with no keyboard or mouse input**, and only if the model fits beside the memory macOS can't page out (idle apps may be swapped while I'm away).
- **Stops it within about 1.5 s** when input arrives, a light-model request needs the memory, the Mac heats up, or memory pressure turns critical. Under warning-level pressure it keeps going while it's still making progress: generating and reading the prompt are judged separately, and every job has a hard time limit.
- Quick light-model requests (mail, voice) only pause it for 3 minutes. Mail that needs the light model waits up to 3 minutes for it, so the two share the Mac.
- Measured under these rules with everyday apps open: 24–25 tokens/s, with about 87% of speculative drafts accepted.
- Runs a job queue with retries, where interruptions don't count as failures. Jobs simply wait for the next idle window.
- Owns its server through a tagged process, so a model started by hand is never killed.

## The model swapper (for coding while I'm at the Mac)
Coding agents use one OpenAI-compatible endpoint with three choices: "auto" (the 27B when it fits, else the 12B, sticky for a session), or either model by name. Picking the 27B by name never silently falls back: if it can't run, the agent gets an error saying why. Lexi's own requests still stop it within about 2 s, and the agent retries on the 12B. While the 27B is loaded, only critical pressure or sustained heavy swapping stops it, thresholds chosen from recorded sessions.

**Five mock coding tasks, each checked automatically:**

| | 27B (2-bit) | 12B |
|---|---|---|
| Passed | 5 of 5 | 4 of 5 (ran out of output on the explanation task) |
| Total time | 10.5 min | 22 min |
| Malformed tool calls | 0 | 9 |

**Delegating from a bigger agent.** An experiment: Claude reads the repo and writes a precise brief, the local 27B does the change in an isolated git worktree, and the result is checked by command and reviewed before anything is applied. It worked for narrow jobs (tests for named functions, a one-function bug fix). The failures taught more than the successes: a verbose test command filled the model's 32k window, and briefs need to name files and say exactly how to mock anything that touches real state.

## A small comparison
Fable was compared with another fine-tune of the same 27B base (IQ4_XS), on a handful of our own prompts with all apps closed. Fable gave more correct answers; the other was 20–30% faster. It's an informal test, not a benchmark, and Fable stayed.

Method for future comparisons: measure peak memory at 8k, 16k and 32k context with normal apps open, replay 30–50 real past cases with known answers, and test tool calls against injected instructions, not just whether the JSON is valid.

## Tools
[`har-trim`](../tools/har-trim) shrinks browser captures so they fit in a local model's context window.
