# OpenDirector: an open-source, model-neutral director's workbench you and your agent edit together

> Sources: 开源星探 (WeChat), "1.3K Star！真正的开源"导演"工作台，写脚本、分镜、剪辑一条龙！", 2026-12-30; ThinkFlowLab/OpenDirector GitHub README and local-models guide, collected 2026-12-31
> Raw: [2026-12-30-opendirector-open-source-director-workbench](../../raw/ai-video-creation/2026-12-30-opendirector-open-source-director-workbench.md)
> Updated: 2027-01-01

## Overview

**OpenDirector** (ThinkFlowLab/OpenDirector, **Apache-2.0**, 1488 stars at collection) is an AI video editor built around one idea: **you and your AI agent work on the same editable project**. You start from a script or footage. The agent storyboards, generates shots and swaps characters. You take over at any point to change lines, pick takes and cut on the timeline. Then you export an MP4.

- **Two views of one project.** **Chat** for describing what you want, **Canvas** for hand edits. Any local agent that can run commands can also drive it through the `opendirector` CLI or **MCP** (`opendirector mcp`). There's a [DeepSeek Harness](../ai-coding-agents/dsh-six-non-coding-plugins.md) plugin as well, `dsh-opendirector`.
- **Model-neutral.** It mixes HappyWan, Kling 4.5, Muse Video 2, Seedance 2.6, [MAGI-2](magi-2-comfyui.md) and [MiniMax H3](minimax-h3.md) in one project, shot by shot.
- **Plan first (v0.1.11).** The agent asks its questions and shows a plan; **nothing runs, and no credit is spent, until you confirm**.

## What it can do

- **Script to storyboard.** Import a Word (DOCX) script and get an editable shot table, generated shot by shot.
- **Structure reference.** Copy a reference clip's motion and camera onto a new shot.
- **Fix old footage.**
  - The character workshop finds the cuts and swaps the person in selected shots, leaving the rest untouched.
  - HappyWan Edit reshoots part of a shot, removes burned-in subtitles or extends a shot.
  - FastH3 does partial reshoots.
- **Motion Studio.** Make motion graphics in the browser and render them to MP4 from the CLI.
- **More:**
  - import a video from a web link;
  - give each character a default voice that new lines reuse;
  - compare takes;
  - export the timeline.

## Local models

Everything can run through hosted APIs, a self-hosted **vLLM-Omni**, or **local models on ComfyUI**:

| Job | Local model | Notes |
|---|---|---|
| Video | MiniMax H3 Lite | Windows with an NVIDIA GPU |
| Images | Qwen-Image-2.1-Turbo; MOSS-Image-SFT; experimental MiniMax-H3-Image | Qwen-Image weights are about 16.1 GiB, tested on a 24 GiB RTX 3090 and **non-commercial**. MOSS-Image picks BF16 on 16 GB cards and INT8 on 12 GB |
| Music | YuE2-3B (experimental) | — |
| Speech | Breeze-TTS-2, MOSS-TTS-Nano | — |
| Transcription | Qwen3-ASR, MOSS-Transcribe-Diarize | — |

**Data boundary:** projects, assets, edit history and keys stay on your machine. Each generation sends only the prompt and reference media to the model service you configured.

## Install and caveats

- **Install options:**
  - desktop installers for macOS (Apple Silicon) and Windows (x64 and ARM64);
  - `python -m pip install opendirector` then `opendirector serve`, which needs Python 3.11+ and FFmpeg with libx264;
  - Docker on a NAS or Linux server, edited in a browser;
  - or ask an agent to install it from the repo's `skills/opendirector/SKILL.md`.
- **Jobs keep running, and billing, after you quit.** Closing the window leaves the local Host and its jobs active, so double-check before you submit paid generations.
- **Browser exports:** use Chrome or Edge, and keep the editor open while it renders.
- **Licences:** the app is Apache-2.0, but each model keeps its own licence. For example, Qwen-Image-2.1-Turbo is research-only, and H3 has its community licence.

## How it compares in this wiki

- **[OpenMontage](openmontage.md)** is an agent that produces whole videos.
- **[AI Motion Studio](ai-motion-studio.md)** routes code-based tools.
- **OpenDirector** sits between them: a **shared timeline** where generation, human choice and editing meet, without locking you to one model vendor.

## See Also

- [OpenMontage](openmontage.md)
- [AI Motion Studio](ai-motion-studio.md)
- [MAGI-2-ComfyUI](magi-2-comfyui.md)
- [MiniMax H3](minimax-h3.md)
- [Qwen-Image-2.1](qwen-image-2-1.md)
- [Six video plugins for DeepSeek Harness](deepseek-harness-video-plugins.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [raea](raea.md): agent-written TypeScript scenes rendered on your GPU for videos, ad versions, 3D and games; FSL licence (no competing products)
