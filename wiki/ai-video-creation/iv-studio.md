# IV Studio (hollisorg/iv-studio)

> Sources: Infinite Variance / Hollis Organization Inc, hollisorg/iv-studio GitHub README and repository metadata, collected 2026-12-10
> Raw: [iv-studio-readme](../../raw/ai-video-creation/iv-studio-readme.md)
> Updated: 2026-12-29

## Overview

IV Studio (hollisorg/iv-studio, MIT, JavaScript/Electron) is a free desktop app from Infinite Variance for making short films with **MiniMax H3** on your own PC. It runs on Windows, Mac and Linux. It is a front end for **your own ComfyUI**: every picture, video and song is a ComfyUI job, sent through ComfyUI's HTTP API using graphs that IV Studio builds in code. Nothing leaves the machine unless you choose the cloud. The repo is young but very feature-dense: 185 stars, created 2026-10-28.

## What it does

- **Shots.** Write a shot, or have the prompt writer turn a plain idea into an H3 prompt. Make one to three quick previews, then finish the best one at 1 to 2 MP. Takes are ranked by likeness and sharpness, and a Review flags problems.
- **Projects.** A six-step wizard: idea → script → cast and places → storyboard/animatic → filming → finished film. Version 1.2 adds commercials and music videos, and a "crew and director" that takes a storyboard to a finished cut, waiting for your OK on anything paid.
- **Characters.** Recurring actors, either as trained H3 LoRAs with a trigger word or as "RefMods" made from a few pictures. Training runs free on your own GPU (Fizgig) or on RunPod/Modal.
- **Voices.** VoxCPM2 and Whisper, run locally, with lip-synced lines.
- **Music.** MiniMax Music 3 for full songs, or ACE-Step 1.5 for drafts.
- **Images.** Eight image model families.
- **Edit.** A Premiere-style editor. It can generate new footage on the timeline (extend, bridge, retake) and export for Premiere, Resolve and Final Cut.
- **Workflows:**
  - Sequences
  - Sizzle: turns a website into a promo film
  - Reel: cuts to a song's beat
  - Replace: swaps a person or scene
  - Shinobi: an agent cuts an edit in code
- **Models.** Version 1.2 adds MAGI-2, Seedance 2.5 and LTX 2.5 alongside H3. Paid providers are your own Comfy account, a Higgsfield plan or key, fal.ai, or OpenRouter (for the prompt writer). Prices are shown before every paid take.

## Agents

- **In-app chat.** Drives your own Claude Code, Codex or Hermes (on your own plan), or a local Ollama model. Anything that deletes, costs money, installs or changes a setting shows an Allow / Don't allow card first.
- **MCP server.** A local stdio MCP server exposes almost everything the window can do. Settings → Agents adds an IV Studio skill to Claude Code, and the menu items appear as `/mcp__iv-studio__…` slash commands.

> **Status: Disputed**
> The README body says the MCP server has 214 tools; the GitHub description says 247 MCP tools.

## Requirements

- **GPU.** An NVIDIA GPU: it is tested on 24 GB of VRAM (RTX 4090) and works with 16 GB. 64 GB of system RAM is recommended.
- **No suitable GPU?** Render on your own RunPod or Modal account (billed by the second, with an idle auto-shutdown) or on Comfy Cloud.
- **ComfyUI** 0.33 or newer. IV Studio can download the official portable build for you, and installs pinned node packs.
- **Disk.** About 60 GB for the H3 models.

## Licences and terms

- The app is MIT. The bundled FFmpeg is GPL.
- Using H3 means agreeing to IV Studio's terms of use, which require:
  - consent from real people
  - nothing involving minors
  - disclosing that the content is AI-made
- The MiniMax H3 Community Licence excludes the EU, the UK, South Korea and the USA (see [MiniMax H3](minimax-h3.md)).
- InsightFace's face models are non-commercial research use only.

## See Also

- [MiniMax H3](minimax-h3.md)
- [FreeVideo](freevideo.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [Local short-film pipeline on one 16 GB GPU](local-16gb-short-film-pipeline.md): Z-Image-Turbo → H3 in Tela (INT4, 4-step AnyFlow2, ~127 s/shot) → CosyVoice2; run jobs one at a time
- [MAGI-2-ComfyUI](magi-2-comfyui.md): run the 482B MAGI-2 audio-video model locally at ~8 GiB VRAM by NVMe expert streaming (non-commercial licence)
