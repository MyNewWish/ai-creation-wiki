# DramaClaw

> Sources: dramaclaw, DramaClaw GitHub README and repository metadata, collected 2026-12-10
> Raw: [dramaclaw-readme](../../raw/ai-video-creation/dramaclaw-readme.md)
> Updated: 2026-12-10

## Overview

DramaClaw (dramaclaw/dramaclaw, Python + React) is a self-hostable "production line for AI drama". It takes a manuscript to finished episodes, or a one-line brief to a short film. The authors say it is the pipeline their own team uses every day. As of collection: 6539 stars; created 2026-03-27.

It has three parts that share one asset library:
- **Xia Director:** the built-in agent. It plans a workflow from a brief, lays out canvas nodes and runs them once you confirm.
- **XiaHua:** an infinite node canvas for images, video, audio, 3D sets, interactive stories, scripts and web pages.
- **Series (XiaJi):** the pipeline. It does structured ingest of a novel or screenplay (Fountain supported), scripts, storyboards, voice-over and episode assembly. Every stage is an independent, resumable task.

## Notable features

- **3D Previz Stage:**
  - blockout from a reference image
  - mannequins with walk cycles on a timeline
  - multiple cameras with a live-cut program track
  - recordings go back onto the canvas as references
- **Interactive stories:** branching narratives with variables, timed choices and multiple endings, exported as a standalone HTML player.
- **Skills and Recipes:** built-in workflow catalogs, and you can import an external `SKILL.md` or ZIP.
- **Style wall** of 45 short-drama looks.
- **Agent runtime:** ships a bundled, patched Codex runtime by default. The agent model can point at any endpoint with the OpenAI Responses API and tool calls.
- **Agent Kit:** exposes the same workflows over MCP to Codex, Claude Code, OpenClaw and other stdio MCP clients.

## Deployment and models

- **Docker Compose.** No GPU, database or queue is needed: SQLite plus files, and models run behind a gateway. Needs ≥ 2 vCPU / 4 GB.
- **Gateway.** All models connect through an OpenAI-compatible gateway, a fork of New API. Three modes:
  - **Official:** a paid "DC key" from RelayClaw
  - **Custom:** your own provider channels
  - **Hybrid**
- **Adapters** include ComfyUI, MiniMax / Hailuo, Seedance, fal.ai, Kling, Gemini, OpenAI / Sora and Suno.

## Licence

**Elastic License 2.0**, which is source-available rather than OSI open source (GitHub detects it as NOASSERTION).
- You may use, modify and sell what you build, as long as the UI shows a small "Powered by DramaClaw".
- You may not offer the software itself as a hosted service.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [Toonflow](toonflow-app.md)
- [ArcReel](arcreel.md)
