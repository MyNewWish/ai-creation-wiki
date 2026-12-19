# 开源！实时语音助手从云端搬回本地，0.23 秒应答

> Source: https://mp.weixin.qq.com/s/hlHcwlxKDMKgSk903dX-gQ (WeChat article by 掘金GitHub)
> Collected: 2026-12-18
> Published: 2026-11-06

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English (names and numbers verbatim), plus a few short quotes. Read the original at the source link above.

## Facts stated by the article

- Project ming-voice (github.com/JMS1717/ming-voice): at the time of writing 395 star, MIT licence; one author pushed 46 commits in 9 days. Answers 0.23 秒 after you finish speaking; model runs locally and audio never leaves the machine.
- Model: inclusionAI Ming-3.0-audio-tiny, a 9.3B-parameter MoE with 128 experts, 2.7B active per step, split into a Thinker (understands and reasons) and a Talker (speaks). Audio in, audio out in one forward pass, instead of a three-stage pipeline where each step waits for the last — which is what makes sub-0.3-second replies possible.
- Target user: someone with 16G+ VRAM who wants an always-on assistant and does not want living-room conversations sent to the cloud.
- Author's figures: Thinker decodes 115 token/s, first token 80 毫秒, back-transcription word error rate 1.0%.
- Four sources of speed found by reading the code: (1) speculative generation — starts 32 毫秒 after a likely end of speech while still listening, rolls back fully if you keep talking (snapshot/restore in engine.py); (2) turn detection — turn_detect.py uses Pipecat Smart Turn v3 on intonation and wording: 200 毫秒 pause when clearly finished, up to 1.5 秒 when hesitant; (3) echo — echo_guard.py correlates mic input with played audio so only your voice can interrupt; (4) kernels — rocBLAS small-M matmuls replaced by fused Triton kernels, 45 微秒 to 20 微秒; MoE prefill went from five kernels per expert per layer plus a host sync, 120 毫秒 a turn, to 15 毫秒; per-token steps captured as HIP graphs, 8.7 毫秒 each.
- Talker: Qwen2 + 10-step DiT + AudioVAE, RMSNorm and bias fused into small GEMMs, static KV cache; VAE streams in 80 毫秒 chunks and playback starts after the first two.
- Quote: 「它的快，来自把该算的东西挪到你说话的间隙里去算。」
- engine.py is 8.7 万字节 of operator-level code; tools.py 7.4 万字节. anchors/ (voice weights), dev/ (voice design and profiling scripts) and e2e/questions/ (end-to-end test questions) are kept in the repo — the author open-sourced the debugging process too.
- Tools: web search (DuckDuckGo out of the box, Brave key for fresher results), weather (Open-Meteo), timers that survive restart and ring twice more if unanswered, lists and memory (up to 40 条 memories sent each turn), Home Assistant (long-lived token), Jellyfin and hand-off to Hermes Agent.
- Guard rails: state-changing actions never run in a speculative reply; unlocking, opening the garage and disarming alarms are confirmed first; a reply saying it cannot get real-time data is intercepted and replaced by a real search; a claimed list change without a tool call gets the call made for it. Short quote: 「作者在防模型嘴上撒谎。」
- Home Assistant integration reads the device registry and resolves lights by room; doorbell, washer and garage-door events can be announced. Phone use by QR code; 7 voices plus 5 到 15 秒 cloning. OpenAI-compatible API: /v1/audio/speech first audio 0.12 秒.
- Install: one-line install.sh on Linux, one-line install.ps1 on Windows; installs dependencies, detects the GPU, downloads a 20G model, adds a menu icon; rerunnable. AMD: PyTorch bundles ROCm 7.2, the kernel's amdgpu driver suffices.
- VRAM: 16G is the floor; 24G cards run bf16 at 20.5G; below 23G it switches to int8 experts at 12.5G; 12G cards do not fit.
- At the time NVIDIA support was experimental and the README said it was untested on 16G NVIDIA cards. Apple Silicon unsupported (Triton kernels via flash-linear-attention). Chinese and English only; one session per machine; 30G free disk. Home Assistant Assist via Wyoming waits until you finish and cannot be interrupted, so it is slower than the native UI.
- Installer details: MALLOC_ARENA_MAX set to 2 (otherwise audio buffers fragment, +50M per conversation); TORCHINDUCTOR_COMPILE_THREADS set to 1 (otherwise fla's torch.compile leaves 16 idle compile processes using 0.6G).
- Verdict: few real-time voice projects run on AMD GPUs; this one runs smoothly with a complete UI and smart-home control. 0.23 秒 sits within normal human turn gaps. 16G VRAM excludes most people. The most valuable part is the Triton kernel work, not the feature list.
