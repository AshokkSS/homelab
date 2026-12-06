# Local AI on a 24 GB Mac mini

## What runs where
| Role | Model | Runtime | Why |
|---|---|---|---|
| Always-on router and quick answers | Gemma 4 12B QAT (7.2 GB) | Ollama | Small enough to stay loaded next to normal apps, and it has vision. |
| Heavy jobs and private coding | Qwen 4 35B-A3B (mixture of experts, ~3B active per token), unsloth 2-bit (11.9 GB core), 32k context | llama.cpp, built from source | Won a benchmark of seven builds on this Mac (below): about 80 tok/s, against 19.5 for the 27B it replaced. Until December 2026 this was Qwen3.8-27B "Fable" MTP at 2-bit. |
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

## Choosing the heavy model: a seven-build benchmark (December 2026)
Qwen 4 35B-A3B is a mixture-of-experts model: 35B parameters, but only about 3B are read per token, so it's fast as long as it fits. Two of its parts matter on a 24 GB Mac: an 11.5 GB per-token lookup table (the "Engram") that llama.cpp's lazy mode leaves on the SSD and reads on demand, and a small multi-token-prediction (MTP) head used for speculative decoding.

**Method.** The Mac was emptied first. Speed: a baseline with default flags, then one change at a time on three fixed prompts (code, prose, list) plus a 12k-token prompt-reading test; any run that swapped 50 MB or more didn't count. Then five mock agent tasks, and three real bugs from this repo given as symptom-only briefs (no fix described), each checked by hidden tests the model never saw, repeated three times for the top builds. Codex reviewed the method and conclusions afterwards; the wording below follows its corrections.

| Model (best valid setup) | tok/s | Agent tasks | Bug fixes fully correct |
|---|---|---|---|
| **Qwen 4, 2-bit IQ2_XXS (chosen)** | **80** | 5/5, 1.6 min | 5 of 9 (6 of 9 at 64k context) |
| Qwen 4, 2-bit IQ2_M | 76 | 5/5 | 6 of 9, within noise, but 3 GB more memory |
| Qwen 4, 3-bit IQ3_XXS | 63 (only fits with 2 expert layers on the CPU) | 5/5 | 1 of 3 |
| Qwen 4, an uncensored fine-tune | 71 | 5/5 | 1 of 3 |
| Qwen3.8-27B, 3-bit / 2-bit (the previous default) | 21 / 19.5 | 5/5, 7 min | 1 of 3 / 2 of 6 |

**What moved the speed from 62 to 80 tok/s**, each kept only if it won: one server slot instead of four (the default swapped), lazy Engram, the MTP head quantised to 4-bit, drafting 2 tokens ahead instead of 3, an 8-bit KV cache, and bigger prompt batches. Things that didn't help: more CPU threads, a 4-bit KV cache, and a lower sampling temperature (same 5 of 9).

**Lessons.** The limit on this Mac is the 20 GB the GPU may use, not speed. "Thinking" mode had to be off for agent work: with it on, the model deliberated and fixed none of the three bugs. Repeating the bug tasks mattered: a single run put the same build anywhere from 1 to 3 of 3. And memory under real agent load (agent, git worktree and test runs) was tighter than any speed test showed, which is why the smaller 2-bit build won.

## The heavy/light switcher
The heavy model must never sit in memory while the Mac is in use. A small supervisor:
- Starts it only after **20 minutes with no keyboard or mouse input**, and only if the model fits beside the memory macOS can't page out (idle apps may be swapped while I'm away).
- **Stops it within about 1.5 s** when input arrives, a light-model request needs the memory, the Mac heats up, or memory pressure turns critical. Under warning-level pressure it keeps going while it's still making progress: generating and reading the prompt are judged separately, and every job has a hard time limit.
- Quick light-model requests (mail, voice) only pause it for 3 minutes. Mail that needs the light model waits up to 3 minutes for it, so the two share the Mac.
- Measured under these rules with everyday apps open (with the earlier 27B): 24–25 tokens/s, with about 87% of speculative drafts accepted.
- Runs a job queue with retries, where interruptions don't count as failures. Jobs simply wait for the next idle window.
- Owns its server through a tagged process, so a model started by hand is never killed.

## The model swapper (for coding while I'm at the Mac)
Coding agents use one OpenAI-compatible endpoint with three choices: "auto" (Qwen when it fits, else the 12B, sticky for a session), or either model by name. Picking Qwen by name never silently falls back: if it can't run, the agent gets an error saying why. Live coding comes first: Lexi's background jobs (mail, the DNS-block reviewer, deal checks) wait for the session to end instead of stopping Qwen. They can tell a coding session is running and defer without counting it as a failure, so the mail worker keeps delivering rule-based alerts meanwhile. Requests I make myself still stop it within about 2 s, and the agent retries on the 12B. This came from a log: one 15-minute job was stopping every coding session because a backlog it couldn't clear kept it asking for the 12B. While Qwen is loaded, only critical pressure or sustained heavy swapping stops it, thresholds chosen from recorded sessions.

**Five mock coding tasks, each checked automatically** (before the switch to Qwen 4, which did all five in 1.6 minutes):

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
