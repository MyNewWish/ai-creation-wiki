# Open-source alternatives to OpenAI Skydive: voice-and-screen computer control (Freefall, Opensky, DeskDive, Dive Makeup)

> Sources: 逛逛GitHub (WeChat), "这 10 个新出炉的 GitHub 开源项目，一个比一个有意思", 2026-12-26; GitHub repository metadata, collected 2026-12-26
> Raw: [2026-12-26-ten-new-github-projects-roundup](../../raw/ai-coding-agents/2026-12-26-ten-new-github-projects-roundup.md)
> Updated: 2026-12-26

## Overview

OpenAI's **Skydive** lets an AI watch your screen and operate the computer by voice. Within days, several open-source copies appeared, all created between 2026-12-14 and 2026-12-17:

| Project | Platforms | Licence | Stars | Notable |
|---|---|---|---:|---|
| [Freefall](https://github.com/walidboulanouar/freefall) | macOS 14+ on Apple silicon | MIT | 44340 | voice control with OpenAI, Claude, Gemini and others; for Macs that can't run Skydive (not on macOS 26) |
| [Opensky](https://github.com/saadkamal/opensky) | Windows, macOS, Linux | MIT | 8788 | works offline on Mac and Windows after a ~1.9 GB model download |
| [DeskDive](https://github.com/lymvista/DeskDive) | Linux, macOS, Windows | Apache-2.0 | 6509 | Rust, a dozen-odd MB; Claude Code and Codex can take over mouse and keyboard **via MCP** |
| [Dive Makeup](https://github.com/web-casa/divemakeup) | macOS, Windows, Linux | Apache-2.0 | 1515 | tutor mode: talks you through software by drawing circles and arrows on screen; can use Qwen |

## Uses for creators

- **Learning a tool.** Dive Makeup's on-screen tutoring mode suits learning Blender, DaVinci Resolve or a game engine.
- **Driving GUI-only apps.** DeskDive's MCP takeover lets a coding agent operate apps that have no API or MCP of their own.

## Cautions

- **Days-old projects.** Expect rough edges, and star counts from hype.
- **Full control of your computer.** These agents see your screen and click for you, which is far more access than a read-only tool like [Agent Reach](agent-reach.md).
  - Prefer read-only or annotate-only modes when available.
  - Keep secrets and banking off-screen.
  - Read what you install; see [Agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md).
- **Cloud models see your screen.** Unless you run a local model, screenshots go to the model provider.

The same roundup also covered [Blender Anything](../ai-3d-and-motion/blender-anything.md), [Humanoit](../ai-3d-and-motion/humanoit.md), [OpenTV](../ai-video-creation/opentv.md) and [nb3-pixel-character-craft](../ai-game-creation/nb3-pixel-character-craft.md). It also listed PaperDraw, an agent harness for research-paper figures, and siri-llm, which swaps Siri's models for your own.

## See Also

- [Agent Reach](agent-reach.md)
- [Context Mode](context-mode.md)
- [Agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md)
- [Alma](alma.md): agent harness with phone remote control of the desktop
