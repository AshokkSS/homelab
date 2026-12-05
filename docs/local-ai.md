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
- Starts it only after **20 minutes with no keyboard or mouse input**, and only if the model fits beside the memory macOS can't page out (idle apps may be swapped while I'm away).
- **Stops it within about 1.5 s** when input arrives, a light-model request needs the memory, the Mac heats up, or memory pressure turns critical. Under warning-level pressure it keeps going while it's still making progress: generating and reading the prompt are judged separately, and every job has a hard time limit.
- Quick light-model requests (mail, voice) only pause it for 3 minutes. Mail that needs the light model waits up to 3 minutes for it, so the two share the Mac.
- Measured under these rules with everyday apps open: 24–25 tokens/s, with about 87% of speculative drafts accepted.
- Runs a job queue with retries, where interruptions don't count as failures. Jobs simply wait for the next idle window.
- Owns its server through a tagged process, so a model started by hand is never killed.

## A small comparison
Fable was compared with another fine-tune of the same 27B base (IQ4_XS), on a handful of our own prompts with all apps closed. Fable gave more correct answers; the other was 20–30% faster. It's an informal test, not a benchmark, and Fable stayed.

Method for future comparisons: measure peak memory at 8k, 16k and 32k context with normal apps open, replay 30–50 real past cases with known answers, and test tool calls against injected instructions, not just whether the JSON is valid.

## Tools
[`har-trim`](../tools/har-trim) shrinks browser captures so they fit in a local model's context window.
