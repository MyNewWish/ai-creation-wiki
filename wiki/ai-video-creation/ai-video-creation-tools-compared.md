# AI video creation tools compared

> Sources: GitHub READMEs and repository metadata of the eighteen repos below, collected 2026-12-10; locraftapp LocAvatar README, collected 2026-12-12; 土著哥聊AI (WeChat) on MotionHarness, 2026-11-18; zaylora video-canvas README, collected 2026-12-17; nexu-io opentv README, collected 2026-12-17; shengshu-ai Vidu-S3 README and LICENSE, collected 2026-12-19; AIGC Studio on Vidu S3, 2026-12-19; sarpstar cinecode README, collected 2026-12-20; AI开源无界 on cinecode, 2026-11-18; eternityspring shuohao-skills README, collected 2026-12-20; 起源创业笔记 on shuohao-skills, 2026-12-20; jtydhr88 ComfyTV README, collected 2026-12-22; lcy362/agnes-video-generator metadata and 小众学习 (WeChat) on Agnes Video Generator, 2026-12-26; anomalyco/bloodshot README, collected 2026-12-26; Mantux775/NVAI-open README, collected 2026-12-27
> Raw: [aid-studio-readme](../../raw/ai-video-creation/aid-studio-readme.md); [arcreel-readme](../../raw/ai-video-creation/arcreel-readme.md); [artcraft-readme](../../raw/ai-video-creation/artcraft-readme.md); [dramaclaw-readme](../../raw/ai-video-creation/dramaclaw-readme.md); [freevideo-readme](../../raw/ai-video-creation/freevideo-readme.md); [iv-studio-readme](../../raw/ai-video-creation/iv-studio-readme.md); [nomi-readme](../../raw/ai-video-creation/nomi-readme.md); [open-ai-canvas-readme](../../raw/ai-video-creation/open-ai-canvas-readme.md); [openfield-readme](../../raw/ai-video-creation/openfield-readme.md); [openmontage-readme](../../raw/ai-video-creation/openmontage-readme.md); [short-drama-factory-readme](../../raw/ai-video-creation/short-drama-factory-readme.md); [toonflow-app-readme](../../raw/ai-video-creation/toonflow-app-readme.md); [awesome-short-drama-skills-readme](../../raw/ai-video-creation/awesome-short-drama-skills-readme.md); [huobao-drama-readme](../../raw/ai-video-creation/huobao-drama-readme.md); [printfilm-readme](../../raw/ai-video-creation/printfilm-readme.md); [huashu-art-motion-readme](../../raw/ai-video-creation/huashu-art-motion-readme.md); [story-to-handdrawn-video-readme](../../raw/ai-video-creation/story-to-handdrawn-video-readme.md); [cs-board-readme](../../raw/ai-video-creation/cs-board-readme.md); [locavatar-readme](../../raw/ai-video-creation/locavatar-readme.md); [2026-11-18-motionharness-agent-motion-graphics-workbench](../../raw/ai-video-creation/2026-11-18-motionharness-agent-motion-graphics-workbench.md); [video-canvas-readme](../../raw/ai-video-creation/video-canvas-readme.md); [opentv-readme](../../raw/ai-video-creation/opentv-readme.md); [vidu-s3-readme](../../raw/ai-video-creation/vidu-s3-readme.md); [2026-12-19-vidu-s3-real-time-avatar-editing-game](../../raw/ai-video-creation/2026-12-19-vidu-s3-real-time-avatar-editing-game.md); [cinecode-readme](../../raw/ai-video-creation/cinecode-readme.md); [2026-11-18-cinecode-skill-renders-animated-films-in-code](../../raw/ai-video-creation/2026-11-18-cinecode-skill-renders-animated-films-in-code.md); [shuohao-skills-readme](../../raw/ai-video-creation/shuohao-skills-readme.md); [2026-12-20-shuohao-skills-script-quality-gates](../../raw/ai-video-creation/2026-12-20-shuohao-skills-script-quality-gates.md); [popost-readme](../../raw/ai-video-creation/popost-readme.md); [2026-12-20-popost-remake-viral-social-posts](../../raw/ai-video-creation/2026-12-20-popost-remake-viral-social-posts.md); [lemo-animi-readme](../../raw/ai-video-creation/lemo-animi-readme.md); [2026-12-21-lemo-animi-one-line-stop-motion](../../raw/ai-video-creation/2026-12-21-lemo-animi-one-line-stop-motion.md); [comfytv-readme-excerpt](../../raw/ai-video-creation/comfytv-readme-excerpt.md); [cinetic-readme](../../raw/ai-video-creation/cinetic-readme.md); [popost-readme-2026-12-24](../../raw/ai-video-creation/popost-readme-2026-12-24.md); [nanolize-code2video-readme](../../raw/ai-video-creation/nanolize-code2video-readme.md); [2026-12-18-opentv-200-templates-1062-stars](../../raw/ai-video-creation/2026-12-18-opentv-200-templates-1062-stars.md); [2026-12-26-agnes-video-generator-free-key-720p](../../raw/ai-video-creation/2026-12-26-agnes-video-generator-free-key-720p.md); [bloodshot-readme](../../raw/ai-video-creation/bloodshot-readme.md); [nvai-open-readme-excerpt](../../raw/ai-video-creation/nvai-open-readme-excerpt.md); [explainer-video-readme-excerpt](../../raw/ai-video-creation/explainer-video-readme-excerpt.md); [video-use-readme](../../raw/ai-video-creation/video-use-readme.md); [magi-2-comfyui-readme-excerpt](../../raw/ai-video-creation/magi-2-comfyui-readme-excerpt.md); [ai-motion-studio-readme](../../raw/ai-video-creation/ai-motion-studio-readme.md); [2026-12-30-opendirector-open-source-director-workbench](../../raw/ai-video-creation/2026-12-30-opendirector-open-source-director-workbench.md); [raea-readme-excerpt](../../raw/ai-video-creation/raea-readme-excerpt.md)
> Updated: 2027-01-01

## Overview

Twelve open-source (or source-available) AI video tools were ingested together. They fall into four groups:
1. **Agent-orchestrated pipelines.** Your coding agent (Claude Code, Codex…) is the director.
2. **Self-hosted drama/short-video workbenches.** Mostly Chinese, aimed at 漫剧 and 短剧 production.
3. **Desktop studios.** Local-first apps that drive models on your PC or your own accounts.
4. **Engines and helpers:** an inference engine and a script-writing skill.

Star counts are GitHub's as of collection.

## Comparison

| Tool | Group | Licence | Language | Stars | Agent integration | Local models |
|---|---|---|---|---|---|---|
| [OpenMontage](openmontage.md) | Agent pipeline | AGPL-3.0 | Python | 86864 | Agent *is* the orchestrator (CLAUDE.md, CODEX.md…) | Yes (WAN, Hunyuan, LTX, Piper) |
| [nano-code2video (NVIDIA nanolize)](nano-code2video.md) | Agent skill + multi-agent harness | Apache-2.0 | Python | 3008 | Skills for Claude Code, Codex, Cursor, Gemini; Slurm harness runs Codex + Claude Code agents | No (code-built: Blender, Three.js, GLSL, C++) |
| [Bloodshot (Anomaly)](bloodshot.md) | Code-first film engine (one language) | MIT | Blood | 2774 | SKILL.md + AGENTS.md; CPU `verify`, `--pick`, `--set`, `catalog`, `qa` for agent loops | No (code-built: path tracing, simulation, synthesized sound) |
| [Cinetic](cinetic.md) | Agent skill | MIT | Python / Remotion (TypeScript) | 12506 | Skill + Claude Code / Codex plugin; brief → launch film + editable source | No (code-built motion design) |
| [ArtCraft](artcraft.md) | Desktop studio | MIT / Apache-2.0 | Rust | 43446 | — | No (hosted providers) |
| [Toonflow](toonflow-app.md) | Workbench | MIT | TypeScript | 24156 | MCP and A2A | ComfyUI, local LLMs |
| [ArcReel](arcreel.md) | Workbench | AGPL-3.0 | Python | 7494 | Built-in agent | — |
| [DramaClaw](dramaclaw.md) | Workbench | Elastic-2.0 | Python | 6539 | Xia Director (Codex runtime); Agent Kit over MCP | ComfyUI via gateway |
| [Vidu S3](vidu-s3.md) | Model (real-time avatar and video editing) | Vidu S3 Community Model License (territory-restricted; not OSI) | Python | not collected | Bundled prompt-writing skills | Yes: Pro MoE / Mini dense backbones; Studio configs use 8 NVIDIA GPUs |
| [LocAvatar](locavatar.md) | Engine (real-time avatar) | Vidu S3 Community Model License (territory-restricted; not OSI) | C++/CUDA | 127 | — (Web demo; OpenAI-compatible LLMs) | Yes: VAD, ASR, TTS, Vidu S3 Avatar Mini, NanoVSR on one NVIDIA GPU |
| [FreeVideo](freevideo.md) | Engine | Apache-2.0 (code) | Python | 6182 | Agents can drive it (v0.4.0) | Yes: H3 in 8 GB VRAM |
| [ComfyTV](comfytv.md) | Workbench (canvas inside ComfyUI) | GPL-3.0 | JavaScript | 1217 | Built-in Bot (Claude Code, Codex, Qwen Code); 51-tool MCP server; skills | Yes (your ComfyUI workflows: LTX, MiniMax H3, SD1.5…) |
| [OpenTV (OpenDesign TV)](opentv.md) | Workbench (canvas, local-first) | Apache-2.0 | TypeScript | 2547 | BYOA: 22 local agents drive the canvas over 49 MCP tools | Roadmap (local MiniMax H3 / ComfyUI) |
| [连镜 (video-canvas)](video-canvas.md) | Workbench (multi-user, self-hosted) | MIT | Go/TypeScript | not collected | Canvas agent 小镜; `vc` CLI + skill for Claude Code/Codex | — (20+ hosted-API plugins) |
| [Open AI Canvas (影策)](open-ai-canvas.md) | Workbench | MIT | TypeScript/Go | 2251 | Canvas Agent | — |
| [AID Studio](aid-studio.md) | Workbench | MIT | Java | 2017 | Setup agent in OpenCode | — |
| [Agnes Video Generator](agnes-video-generator.md) | Engine (self-hosted web app on free cloud models) | MIT | Python/TypeScript | 1434 | Optional agent skill (agnes-video-generator-skills) | No (free Agnes AI cloud models + Edge TTS) |
| [Short-Drama Factory](short-drama-factory.md) | Script skill | MIT | Python | 790 | Is itself a `SKILL.md` | n/a |
| [Nomi](nomi.md) | Desktop studio | AGPL-3.0 | TypeScript | 688 | Built-in agent; MCP (24 tools) | ComfyUI |
| [IV Studio](iv-studio.md) | Desktop studio | MIT | JavaScript | 185 | Chat with your Claude Code/Codex/Hermes; MCP server | Yes: own ComfyUI |
| [NVAI-open](nvai-open.md) | Desktop studio (Windows + native Mac) | MIT (code; models own licences) | Swift/Python | 102 | MCP server at 127.0.0.1:8100 for Claude Code, WorkBuddy, Cursor | Yes (LTX-2.5, MiniMax H3, Wan 2.2, FLUX, TripoSG via bundled ComfyUI) |
| [Openfield](openfield.md) | Desktop studio | MIT | Python | 5 | `openfield-mcp` (5 tools) | Own ComfyUI or Comfy Cloud |

## Patterns

- **Bring your own agent.** This is the same pattern as [AI game creation tools](../ai-game-creation/ai-game-creation-tools-compared.md):
  - OpenMontage goes furthest, with no orchestrator code at all.
  - IV Studio, Nomi, Openfield, Toonflow, DramaClaw, OpenTV and ComfyTV expose MCP servers so Claude Code or Codex can drive them. OpenTV builds its whole UI as a view over its MCP tools.
  - Nomi and IV Studio stress reusing the user's existing agent subscription.
- **Human gates on spending.** Almost every tool asks before paid generation:
  - OpenMontage's budget caps
  - Nomi's "Ask first"
  - IV Studio's Allow cards
  - Openfield's per-step price
  - ArcReel's cost estimate
- **[MiniMax H3](minimax-h3.md) is the shared backbone.** It is run locally (FreeVideo, IV Studio) or hosted. Its community licence excludes several regions.
- **ComfyUI as the execution layer.** FreeVideo, IV Studio and Openfield are front ends or plugins for ComfyUI. Toonflow, Nomi and DramaClaw can route to it.
- **Infinite canvas + 3D previs** is the standard shape of the Chinese drama workbenches (Toonflow, DramaClaw, AID Studio, 影策). Each pairs a node canvas with a novel-to-episode pipeline and a 3D blocking stage.
- **Licence variety.** Licences differ a lot, so check before commercial use:
  - permissive: MIT/Apache
  - copyleft: AGPL, for ArcReel, Nomi (since 2026-08-01) and OpenMontage
  - source-available: Elastic-2.0, for DramaClaw
  - historical licence changes: Toonflow and Nomi

## Second batch

| Tool | Group | Licence | Stars | What it is |
|---|---|---|---|---|
| [Huobao Drama](huobao-drama.md) | Workbench | CC BY-NC-SA 4.0 (non-commercial) | 18346 | One-sentence-to-drama pipeline with four Mastra agents; Electron desktop |
| [huashu-art-motion](huashu-art-motion.md) | Skill | MIT | 8552 | Art-style animations drawn in code by a coding agent |
| [shuohao-skills](shuohao-skills.md) | Skill set | Apache-2.0 | 7600 (per article) | Seven novel-to-storyboard short-drama skills; 60+ quality gates checked by zero-dependency Node scripts, 1559 self-test assertions |
| [PRINTFILM](printfilm.md) | Workbench | MIT | 7077 | Comic-drama and marketing short-video platform (FastAPI, Docker) |
| [Popost](popost.md) | Skill + CLI + editors | Apache-2.0 + extra terms (no SaaS/resale without licence) | 10772 | Paste a viral video or carousel link; agent returns an editable HTML project, MP4 and 剪映/CapCut draft |
| [Awesome Short Drama Skills](awesome-short-drama-skills.md) | Skill list | CC0-1.0 | 3283 | Curated short-drama skills with blind AI-judged evaluations |
| [Story to Hand-drawn Video](story-to-handdrawn-video.md) | Skill + renderer | MIT | 2605 | Chinese story → hand-drawn diary-comic animation (Remotion) |
| [cinecode](cinecode.md) | Skill | MIT | 2600 多 (per article) | Films written in code: one `film.html` rendered in headless Chrome, no video model |
| [lemo-animi](lemo-animi.md) | Skill/plugin | CC BY-NC 4.0 + extra terms | 几百个 (per article) | One-line stop-motion shorts in eight materials; image sheets cut and moved in code, sample score, frame-pinned review page |
| [CS Board](cs-board.md) | Local workbench | MIT | 819 | Whiteboard/infographic videos with local voice cloning (IndexTTS 2.5) |
| [explainer-video](explainer-video.md) | Skill/plugin | MIT | 7021 | 133 Three.js/Canvas templates styled after YouTube explainer channels; edge-tts voice, readcheck QA, 16:9 + 9:16 |
| [video-use](video-use.md) | Skill/plugin | MIT | 32806 | Edits raw footage via word-level transcripts + on-demand filmstrips; EDL, render, self-eval up to 3 rounds; needs ElevenLabs key |
| [MAGI-2-ComfyUI](magi-2-comfyui.md) | Engine | MAGI Model Community License (non-commercial) | 65 | ComfyUI nodes streaming 482B MAGI-2 (QTIP 2-bit, 128 GB) from NVMe; ~8–10 GiB VRAM; joint video + stereo audio, R2V, DMD2 4–6 step LoRAs |
| [AI Motion Studio](ai-motion-studio.md) | Agent toolkit | MIT (own files; upstream tools vary) | 725 | Routing rules + 6 skills + profile installer over 38 open-source video, 3D, CAD and audio tools; core = HyperFrames, Remotion, FFmpeg; -14 LUFS mastering pipeline |
| [OpenDirector](opendirector.md) | Agent workbench | Apache-2.0 | 1488 | Shared editable project for you and your agent (Chat/Canvas, CLI, MCP); mixes hosted video models; local H3 Lite, image, music, speech and ASR via ComfyUI/vLLM-Omni; plan-first mode |
| [raea](raea.md) | Engine | FSL-1.1-ALv2 (source-available; Apache 2.0 after two years) | 10188 | Agent writes Solid + Three.js TypeScript scenes; GPU render without a browser; shared cut across ad versions and sizes; `raea serve` review, `raea play` games; optional Slang ray tracing |

These add two patterns:
- **Code-drawn animation.** huashu-art-motion, [cinecode](cinecode.md) and Story to Hand-drawn Video render with code (Remotion for the latter; a single headless-Chrome `film.html` for cinecode) instead of a video model. [MotionHarness](motionharness.md), a free 0.1.x tool covered by a WeChat article rather than a README, adds the editing side. Its browser Studio offers preview, a timeline, click-to-mark change requests, version history and export, while the agent edits only the marked part of `src/scene.js`.
- **Non-commercial licences.** Huobao Drama is not open source for commercial use, despite its popularity.

## Not ingested

- **Nomi-comfy-seed:** no such repository was found on GitHub.
- **calesthio/OpenMontage:** redirects to OpenMontageInc/OpenMontage and is covered by that article.

## See Also

- [MiniMax H3](minimax-h3.md)
- [Free repos for a code-built film studio](free-repos-film-studio-list.md)
- [MotionHarness](motionharness.md)
- [AI game creation tools compared](../ai-game-creation/ai-game-creation-tools-compared.md)
- [OpenGame](../ai-game-creation/opengame.md)
- [cinecode](cinecode.md)
- [shuohao-skills](shuohao-skills.md)
- [SparkDiffusion](sparkdiffusion.md): up to 265× faster Wan video via sparse attention + few-step distillation + FP8; SparkStreamer streams H3 video with stereo audio
- [CupCat](../content-tools/cupcat.md): agent edits a real OpenTimelineIO timeline, plus teleprompter and six-platform streaming
- [talkinghead](talkinghead.md): one photo + speech → lip-synced talking video; 169 MB Ditto student, real time on a 4 GB laptop GPU
- [Cinetic](cinetic.md): MIT motion-design skill/plugin; agent turns a brief into a launch film with music, plus the editable code
- [NVIDIA nano-code2video](nano-code2video.md): lean-code skill for agent-made 3D films (Blender, Three.js, GLSL, C++); 68.7% fewer tokens in NVIDIA's 23 comparisons
