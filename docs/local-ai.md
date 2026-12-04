# Local AI on a 24 GB Mac mini

## What runs where
| Role | Model | Runtime | Why |
|---|---|---|---|
| Always-on router and quick answers | Gemma 4 12B QAT (7.2 GB) | Ollama | Small enough to stay loaded next to normal apps, and it has vision. |
| Heavy jobs and private coding | Qwen3.8-27B "Fable" MTP, IQ3_M (14.5 GB) | llama.cpp | The strongest model we've tried that fits. MTP speculative decoding gives about 21 tok/s on this Mac. |
| Main agent and reviewer | Claude Code + Codex | cloud | For hard, multi-step reasoning. |

## Memory budget
24 GB total, minus 6–8 GB for macOS and apps, leaves about 14–16 GB for a model and its KV cache. That's why the 27B runs at 3-bit: at 4-bit there'd be too little room left for a useful context.

## The heavy/light switcher
The 27B model must never sit in memory while the Mac is in use. A small supervisor:
- Starts it only after **20 minutes with no keyboard or mouse input**, and only if at least 9 GB is free once the light model has unloaded.
- **Stops it within about 1.5 s** when input arrives, memory pressure rises, swap grows, the Mac heats up, or a light-model request needs the memory.
- Runs a job queue with retries, where interruptions don't count as failures. Jobs simply wait for the next idle window.
- Owns its server through a tagged process, so a model started by hand is never killed.

## A small comparison
Fable was compared with another fine-tune of the same 27B base (IQ4_XS), on a handful of our own prompts with all apps closed. Fable gave more correct answers; the other was 20–30% faster. It's an informal test, not a benchmark, and Fable stayed.

Method for future comparisons: measure peak memory at 8k, 16k and 32k context with normal apps open, replay 30–50 real past cases with known answers, and test tool calls against injected instructions, not just whether the JSON is valid.

## Tools
[`har-trim`](../tools/har-trim) shrinks browser captures so they fit in a local model's context window.
