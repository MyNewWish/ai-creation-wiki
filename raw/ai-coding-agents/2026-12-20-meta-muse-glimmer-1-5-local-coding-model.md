# Meta开源Muse Glimmer 1.5，单张显卡就能运行AI编程助手

> Source: https://mp.weixin.qq.com/s/nxo7SP7jXOOmUWA0FIzomQ (WeChat article by 终将Ai行)
> Collected: 2026-12-21
> Published: 2026-12-20

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts the wiki cites, paraphrased in English, with names and numbers verbatim. The article lists its sources as Meta Research's release and model card, Artificial Analysis, and the official GitHub instructions.

## Facts

- Meta released Muse Glimmer 1.5 at 北京时间12月19日05:16; the official X post had about 150万 views and over 1.5万 likes (per a snapshot).
- About 300亿-parameter multimodal model, open weights under Apache 2.0, runs locally on a supported consumer single GPU or Mac.
- Release demo: an M5 Max MacBook Pro with 64GB unified memory, Wi-Fi off, local model plus the Pi coding agent, building a neural-network interactive demo in the browser.
- Same architecture and parameter count as the previous generation, retrained for coding, multi-step tasks and tool calls. Meta's numbers, old → new: DeepSWE v1.1 4.4% → 74.1%; Terminal-Bench 4.1-AA 0.5% → 34.9%; OSWorld v2.1 1.9% → 32.1%. The two generations used different reasoning settings, so these are not real-project success rates.
- Artificial Analysis gave it an intelligence index of 31, first among open-weight models under 500亿 parameters at the time.
- Full BF16 weights near 60GB; Meta provides a 4-bit quantised version. Listed devices: 24GB VRAM (RTX 4090, RX 7900 XTX), 32GB (RTX 5090), some M4/M5 Macs with 32GB unified memory.
- Context over 100万 Token; longer context uses more memory — "single GPU" does not mean any GPU, or full million-token context on all hardware.
- Example use (proposed, not tested): a merchant reconciling thousands of monthly orders against bank statements locally — the agent reads files, writes rules, runs tests, fixes errors; human verification still needed.
- No per-token cloud fees and data stays local, but hardware, power and maintenance cost money; networked tools need separate permission management.
- Start: `muse-inference pull glimmer_1_5` then `muse-inference serve`, then connect a compatible coding agent. Links given: huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF and github.com/meta-models/muse-inference.
- View: not proof that local models replace Claude or Codex; a split where basic development runs locally and hard tasks go to stronger cloud models becomes more realistic.
