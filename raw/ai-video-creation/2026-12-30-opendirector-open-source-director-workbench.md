# 1.3K Star！真正的开源"导演"工作台，写脚本、分镜、剪辑一条龙！ (OpenDirector)

> Source: https://mp.weixin.qq.com/s/yeiBY-lA1oa2AdBGoi8j5g
> Collected: 2026-12-31
> Published: 2026-12-30 (WeChat account 开源星探)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English. Repository facts collected 2026-12-31 from https://github.com/ThinkFlowLab/OpenDirector (README and docs/guides/local-models.md, Apache-2.0; GitHub metadata 1488 stars, created 2026-10-26).

## Facts the wiki cites (article)

- OpenDirector is an open-source AI video editor by ThinkFlowLab, about 1.3K stars, Apache 2.0. Slogan: "Make videos with your AI agent."
- Start from a script or footage; the agent storyboards, generates shots and swaps characters; you take over to edit lines, choose takes and cut on the timeline; export MP4. You and the agent edit the same project file — Chat mode and Canvas mode, or any local agent through the opendirector CLI.
- Mix video models in one project: HappyWan, Kling 4.5 Preview, Muse Video 2, Seedance 2.6, MAGI-2, MiniMax-H3.
- Local-first: self-hosted vLLM-Omni, or local models — video MiniMax H3 Lite (Windows + NVIDIA), images Qwen-Image-2.1-Turbo and experimental MiniMax-H3-Image, music YuE2-3B, speech Breeze-TTS-2 and MOSS-TTS-Nano, transcription Qwen3-ASR and MOSS-Transcribe-Diarize.
- Fix old footage: a character-replacement workshop detects cut points and replaces people in chosen shots; HappyWan Edit reshoots parts, removes subtitles, extends shots; FastH3 does partial reshoots.
- Desktop installers for macOS (Apple Silicon) and Windows (x64 / ARM64); Docker for NAS or Linux servers; native Windows ARM64.
- v0.1.11 (2026/12/27): Chat / Canvas modes; plan-first mode (the agent asks questions and gives a plan you confirm before it spends API credit); Motion Studio for motion graphics in the browser, renderable to MP4 from the CLI; DOCX script to editable storyboard; structure reference / storyboard sketches applying a reference clip's motion and camera to new shots; import video from a web link; per-character default voice; MCP via `opendirector mcp`; a DeepSeek Harness plugin dsh-opendirector.
- Install: desktop app; or `python -m pip install opendirector` then `opendirector serve` (Python 3.11+, macOS 15+ Apple Silicon / Windows / Linux x64 glibc 2.35+, FFmpeg with libx264 and ffprobe); or from source (Node.js 24.22.1+), opening http://127.0.0.1:8000; or ask an AI assistant to install via skills/opendirector/SKILL.md.
- Warnings: export timeline MP4 in the browser with Chrome or Edge and don't close the editor while rendering; submitted generation jobs keep running and billing after you quit the app.

## Facts the wiki cites (repository)

- README: projects, assets, edit history and credentials stay on your machine; for each generation only the prompt and reference media go to the configured model service; closing the desktop window leaves the local Host and its running jobs active; a submitted job can keep running and incur charges after you quit the app.
- README: local models run on ComfyUI or vLLM-Omni; Qwen-Image-2.1-Turbo is marked non-commercial licence.
- local-models.md: Qwen-Image-2.1-Turbo on Windows needs an NVIDIA CUDA GPU; the Qwen Research License allows non-commercial research and evaluation only; Comfy-Org weights total about 16.1 GiB; tested on an RTX 3090 (24 GiB VRAM), minimum memory unknown. MOSS-Image-SFT on Windows: a 16 GB or larger card uses BF16, a 12 GB card INT8, and 6 GB and 8 GB cards offload to system memory (experimental).
