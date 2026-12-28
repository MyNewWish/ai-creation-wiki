# 本地 AI 视频生成全链路实战：MiniMax H3 + Z-Image + CosyVoice2 (A full local AI video pipeline on one 16 GB card)

> Source: https://mp.weixin.qq.com/s/_UrlRFfXWhB8JOo7mWng6g
> Collected: 2026-12-28
> Published: 2026-12-27 (WeChat account 新想智成)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping numbers, names and command flags verbatim. The author says all figures are from their own machine. GitHub metadata collected 2026-12-28: sfumato-ai/tela 3280 stars, licence NOASSERTION ("Bare-metal C++20/CUDA inference engine for MiniMax-H3 — +81% faster than ComfyUI, 3 GB VRAM streaming"); NVlabs/AnyFlow 647 stars, Apache-2.0; Tongyi-MAI/Z-Image 12345 stars, Apache-2.0.

## Facts the wiki cites

- Goal: a multi-shot AI short film entirely on one RTX 4060 Ti 16GB, no cloud GPU. Result: 5 shots of 5.17 秒 each, H.264 video plus separate WAV narration; about 15 分钟 of local GPU time.
- Three hard problems: character consistency across shots; VRAM scheduling (the three heavy jobs can't run in parallel on 16 GB); audio-video alignment (model ambient sound is uncontrollable, narration must fit each shot).
- Four layers: (1) script and storyboard by a text LLM API — article to 5-shot JSON, 0 VRAM, ~26s; (2) first frames with Z-Image-Turbo locally — ~14.1 GB, ~35s per 1024×1024 image; (3) video with MiniMax H3 + AnyFlow2 ref2va — ~14 GiB (whole card), 127s–152s per shot in Tela, ~30 分钟 per shot in ComfyUI; (4) narration with CosyVoice2-0.5B locally — ~2.6 GB, ~18s per line.
- Rule: the three local heavy jobs must run one after another; check that free VRAM is at least 13.5 GB before starting one (nvidia-smi).
- Hardware: minimum NVIDIA 16 GB VRAM, 16 GB RAM (32 GB recommended), Windows 10/11, SSD 100 GB + HDD 200 GB minimum. Ada Lovelace (sm_89) cards do not support NVFP4, so H3 must use INT4 weights; don't copy Blackwell NVFP4 configs. Disk: H3 models about 55 GB, Z-Image about 31 GB, temp 50 GB+.
- Tela: a lightweight H3 engine with no Python, a C++20/CUDA 13.4 single binary; `tela doctor` checks GPU, CUDA and model counts; models located via the TELA_MODELS environment variable. Tela 0.6.1 was used.
- RTX 40-series choices: DiT INT4 (w4a8), text encoder INT4 (the NVFP4 text encoder, 15.69 GB, failed on 40-series; the INT4 one is 14.73 GB), video VAE INT8 decode, audio VAE FP32, AnyFlow2 LoRA with :branch (the :fold mode errors on pre-quantised checkpoints). Verify downloads with SHA-256.
- Tela flags: --quant dit=w4a8 --quant text=w4a8 --quant vae-video-dec=int8 --lora anyflow2_h3_ref2va_33b_4step_bf16.safetensors:1.0:branch --sampler euler --steps 4 --cfg 1.0 --shift 12/3 --spark on --size 1024x576 --frames 124.
- Per-shot timing in Tela (1024×576, 124 frames): model load 47.6s (cold start), DiT sampling 57.9s (4 steps), video decode 15.1s, audio encode 0.6s, total 126.9s, peak ~14 GiB. ComfyUI with the same settings took about 30 分钟; Tela was 14 倍 faster.
- Character consistency with ref2va: the Z-Image first frame is the character reference (Reference Image 1); the H3 prompt uses a strict six-part structure (subject_definitions / summary / retention_analysis / detailed_description / overall_soundscape / non_diegetic_music); subject_definitions fully describes the lead's look; retention_analysis states the character's features are fully kept; detailed_description covers only continuous action within the shot, no cuts. Z-Image prompts: English, 80–120 words, realistic film-still style, no on-screen text.
- Z-Image-Turbo settings: bf16 transformer, fixed 9 steps, guidance_scale=0.0, fixed seed; peak ~14.1 GB on the 4060 Ti, so VRAM must be fully freed before H3.
- CosyVoice2-0.5B: zero-shot cloning from a 3–10 second reference clip and its transcript; adaptive speed starting at 0.92, +0.06 if too long, −0.05 if too short, up to 6 attempts to fit the shot. Model load 19.5s; a 7.8s line took 18.5s (RTF 2.09); peak 2,602 MiB; output 24 kHz mono WAV. Tela's own --audio generate ambient sound was nearly inaudible in quiet scenes (mean_volume ≈ -67 dB), so narration is generated separately and merged with FFmpeg.
- Pipeline totals: storyboard 26s; 5 first frames 175s; 5 H3 clips about 10.6 分钟; 5 narration lines 90s; about 70% of time is H3.
- Alternative tested: Wan2.2-TI2V-5B, 20 steps, ~13.4 GB, ~102 秒 for a 3-second 640×480 clip, no native audio.
- Licences per the article: MiniMax H3 community licence (read terms before commercial use); Z-Image and CosyVoice2 Apache-2.0; AnyFlow2 code and LoRA Apache-2.0, base-model licence still applies.
- Gotcha: start ComfyUI directly in the background, never pipe its output through `| head`, or sampling can stop when the pipe closes.
