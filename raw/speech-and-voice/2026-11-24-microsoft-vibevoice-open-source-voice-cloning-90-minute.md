# 微软开源 VibeVoice：10 秒克隆声音、一次生成 90 分钟对话，本地部署免费用

> Source: https://mp.weixin.qq.com/s/zpu8yCuZuODwRkYL9zWHpw (WeChat article by 晚风逐云开)
> Collected: 2026-12-14
> Published: 2026-11-24

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English, plus 1 short quote. Read the original at the source link above.

## Status

- Microsoft's speech model VibeVoice. Pulled by Microsoft soon after release over deepfake concerns (it was "太逼真", too realistic).
- Re-released as open source: MIT licence, free commercial use, ~55k (5.5 万) GitHub stars; output audio is watermarked for tracing and the repo adds terms of use restricting misuse.
- The article put the repo link and deploy commands in its comment section (not collected). No model sizes, benchmarks or release dates given.

## Claimed capabilities

- Voice cloning from a 10 s sample, keeping tone, pauses and breathing; 30 s+ samples improve similarity.
- Multi-speaker dialogue in one pass: e.g. a four-person script, a voice per role, natural turn-taking; pitched for podcasts, radio drama, course dialogues.
- Up to 90 minutes of continuous speech in one generation with stable voice.
- Streaming: ~200 ms to first audio chunk, enabling real-time conversation.
- Speech recognition: transcription in 50+ languages; suggested pipeline transcribe → translate → re-dub.
- Author's opinion: Chinese multi-speaker dialogue is top tier among open models; but test with your own material, not demo samples.

## How it works (article's simplified explanation)

- Long-form stability: rather than drifting sentence by sentence, it continuously compresses the overall style of preceding speech at a very low bit rate (a running "voice outline", 声音提纲), so minute 80 sounds like minute 1.
- Low latency comes from a streaming architecture that emits audio while computing.

## Local deployment

- Windows and Linux. 8GB VRAM for the small version; 16GB+ recommended for the full long-form version.
- Commands given: `git clone https://github.com/microsoft/VibeVoice.git`, `pip install -r requirements.txt`, `python demo.py --model <size>`.
- Community Web UIs and one-click bundles exist.
- Tips: short on VRAM, use the small model, then community quantized/CPU builds or free cloud GPU credits; record clone samples in a quiet room, phone about a fist from the mouth, ~30 s at normal pace, steady emotion, quality over length, avoid heavily compressed WeChat voice clips; OOM mid-generation, split text by paragraph or generate per role and stitch; to integrate, wrap the repo's script interface in an HTTP service.

## Use cases and cost

- Occasional users: pay-as-you-go online services. Heavy or long-form users: run locally (long text is where per-use billing costs most). Private recordings: local is the only option.
- Cloning your own voice is fine; cloning someone else's violates the model's terms of use.
