# OpenMontage

> Sources: OpenMontageInc (formerly calesthio), OpenMontage GitHub README and repository metadata, collected 2026-12-10
> Raw: [openmontage-readme](../../raw/ai-video-creation/openmontage-readme.md)
> Updated: 2026-12-31

## Overview

OpenMontage (OpenMontageInc/OpenMontage, AGPL-3.0, Python) calls itself the "first open-source, agentic video production system". The most distinctive thing is that it has **no code orchestrator**: your AI coding assistant (Claude Code, Cursor, Copilot, Windsurf, Codex) *is* the orchestrator. The repo supplies:
- **YAML pipeline manifests:** what stages exist
- **Markdown "director skills":** how to run each stage
- **Python tools:** the agent's "hands"

It is by far the most-starred repo in this topic (86864 stars as of collection; created 2026-03-29). The old `calesthio/OpenMontage` URL redirects here, and the README still clones from it.

## How it works

- Every pipeline follows the same stages: `research -> proposal -> script -> scene_plan -> assets -> edit -> compose`.
  - The agent reads the manifest, then the stage skill, then calls tools.
  - It self-reviews and checkpoints state as JSON, so runs can resume.
  - It pauses for human approval at creative gates.
- **Three-layer knowledge architecture:**
  - `tools/` + `pipeline_defs/`: what exists
  - `skills/`: OpenMontage's conventions
  - `.agents/skills/`: external technology knowledge packs
- **Per-agent config files** all point to a shared `AGENT_GUIDE.md`:
  - `CLAUDE.md` (Claude Code)
  - `CURSOR.md` (Cursor)
  - `COPILOT.md` (GitHub Copilot)
  - `CODEX.md` (Codex)
  - `.windsurfrules` (Windsurf)
- **Web research is a stage of its own.** The agent searches YouTube, Reddit, Hacker News, news and academic sources before scripting.
- **Backlot** is a local "Living Storyboard" board that fills in as the pipeline runs. It also acts as the approval gate, showing a scene-by-scene contact sheet with per-asset cost before rendering.
- **Reference-video start.** Paste a YouTube video, Short, Reel, TikTok or local clip. The agent analyses its pacing and style, then proposes 2-3 concepts with cost estimates.

## Pipelines

Animated Explainer, Animation, Avatar Spokesperson, Cinematic, Clip Factory, Documentary Montage, Hybrid, Localization & Dub, Podcast Repurpose, Screen Demo, Talking Head. The README also mentions a `character-animation` pipeline.

> **Status: Disputed**
> The pipeline count is inconsistent within the source:
> - The GitHub description says "12 production pipelines".
> - The README feature list says "10+ production pipelines".
> - The pipeline table lists 11.

## Free path (no API keys)

- `make setup` gives you:
  - **Piper TTS** for narration
  - **Archive.org, NASA and Wikimedia Commons** footage, plus Pexels, Unsplash and Pixabay with free keys
  - **Remotion** (React) and **HyperFrames** (HTML/CSS/GSAP) for composition
  - **FFmpeg** for post-production
  - built-in word-level subtitles
- The **Documentary Montage** pipeline builds a CLIP-searchable corpus of real footage and cuts actual motion clips, instead of animating stills.
- With a GPU, local video models are WAN 2.1/2.2, Hunyuan, CogVideo and LTX-Video.

## Providers, governance and cost

- **Providers:** 20+ video providers (Kling, Seedance, Veo 3.1, Runway Gen-4, Grok Imagine, MiniMax / H3, HeyGen and others), 15+ image providers and 10+ TTS providers, plus Suno and ElevenLabs for music.
- **Scored provider selection** weighs seven dimensions: task fit (30%), output quality (20%), control (15%), reliability (15%), cost efficiency (10%), latency (5%) and continuity (5%). Decisions go to an audit trail.
- **Quality gates:**
  - Pre-compose validation and "slideshow risk" scoring block renders that are mostly animated stills.
  - Post-render self-review runs ffprobe, samples frames and checks audio.
- **Budget controls:** estimate, reserve and reconcile spending, in `observe`, `warn` or `cap` mode. Per-action approval kicks in above $0.50 by default.
- **Example cost:** a 60-second animated short ("THE LAST BANANA") reportedly cost $1.33 in generation.
- **Requirements:** Python 3.10+, FFmpeg, Node.js 22.x/24.x/26.x, and an AI coding assistant.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [MiniMax H3](minimax-h3.md)
- [OpenGame](../ai-game-creation/opengame.md), which also builds on HyperFrames for trailers
- [Cinetic](cinetic.md): MIT motion-design skill/plugin; agent turns a brief into a launch film with music, plus the editable code
- [AI Motion Studio](ai-motion-studio.md): routing rules, 6 skills and a profile installer over 38 open-source video, 3D and audio tools for coding agents
- [OpenDirector](opendirector.md): Apache-2.0 model-neutral video workbench where you and your agent edit the same project (Chat/Canvas, CLI, MCP, local models)
