# Muse Glimmer 1.5 (Meta): an open-weight local coding model

> Sources: meta-models, muse-inference GitHub README, collected 2026-12-21; 终将Ai行 (WeChat), Meta开源Muse Glimmer 1.5，单张显卡就能运行AI编程助手, 2026-12-20
> Raw: [muse-inference-readme](../../raw/ai-coding-agents/muse-inference-readme.md); [2026-12-20-meta-muse-glimmer-1-5-local-coding-model](../../raw/ai-coding-agents/2026-12-20-meta-muse-glimmer-1-5-local-coding-model.md)
> Updated: 2026-12-21

## Overview

Muse Glimmer 1.5 is Meta's roughly 30B-parameter multimodal model. Its weights are open under Apache 2.0, and Meta released it on 12月19日 together with **muse-inference**, a local inference engine that needs no API key.

The architecture and size are the same as Glimmer 1.0. The model was retrained for coding, multi-step tasks and tool calls, to act as the brain of a coding agent that runs entirely on your own machine.

Meta's launch demo had the Pi coding agent, on an offline M5 Max MacBook Pro with 64GB unified memory and Wi-Fi off, build an interactive neural-network demo in the browser.

## Reported results

| Benchmark (Meta's numbers) | Glimmer 1.0 | Glimmer 1.5 |
|---|---|---|
| DeepSWE v1.1 (software engineering) | 4.4% | 74.1% |
| Terminal-Bench 4.1-AA (terminal tasks) | 0.5% | 34.9% |
| OSWorld v2.1 (computer use) | 1.9% | 32.1% |

- **Not like-for-like.** The two generations ran at different reasoning settings, so the jump overstates the like-for-like gain. These are not success rates on real projects.
- **Independent score.** Artificial Analysis gave it an intelligence index of 31, first among open-weight models under 500亿 parameters when the article was written.

## Running it

- **Hardware (per the article).** Full BF16 weights are close to 60GB, so you use Meta's 4-bit builds. Listed targets:
  - 24GB GPUs such as the RTX 4090 and RX 7900 XTX;
  - 32GB GPUs such as the RTX 5090;
  - some M4/M5 Macs with 32GB unified memory.

  Context exceeds 100万 tokens, but long contexts need more memory, so running on a single GPU does not mean any GPU or a full million-token window.
- **Software (per the README):**
  - macOS 26.2+ on Apple silicon, or Linux with NVIDIA CUDA 13.2 or an AMD GPU on ROCm 10.0;
  - Python 3.11+;
  - install with `uv pip install muse-inference`, or wheels for ROCm.
- **Quick start:** `muse-inference pull glimmer_1_5`, then `muse-inference serve`. The default checkpoint on Apple silicon and CUDA is text-only. Vision variants are `metal-int4-text-vision`, `cuda-int4-text-vision` (SM80+) and `cuda-nvfp4-text-vision` (SM120 only).
- **Agent launchers:** `muse-inference serve pi` starts the server with Pi; `omp` (Oh My Pi), `hermes` (Hermes Agent) and `opencode` work the same way. Quitting the agent stops the server.
- **Other front ends:** Open WebUI in the browser (`serve --launch open-webui`), or a Python `Client`.
- **Weight formats.** The README points to an ExecuTorch artifact (`.pte`/`.ptn`) on Hugging Face, while the article links a GGUF repo. Check which format your runtime expects.

## Why it matters for creators

- **Private and free per token.** A local coding agent can work on private files (the article's example is reconciling a shop's orders against bank statements) without uploading data or paying per token. That example is a proposal, not a tested project, and real accounts still need human checks.
- **Running costs remain.** Hardware, power and upkeep still cost money, and any networked tools need their own permission controls.
- **A hybrid split.** The article's conclusion: this doesn't replace Claude or Codex, but it makes a split realistic, with routine development local and hard tasks sent to stronger cloud models.

## See Also

- [T3 Code](t3code.md): a desktop client for coding agents
- [OpenBot](openbot.md): a self-hosted AI-employee workbench
- [Rattle](rattle.md): a language for AI-written, machine-proved code
