# OhMyGame (WhiteTowerAI)

> Sources: WhiteTowerAI, WhiteTowerAI/ohmygame GitHub README and repository metadata, collected 2026-12-10; AI愚人众 (WeChat), "开源一人游戏工作室三选一", 2026-12-05
> Raw: [ohmygame-readme](../../raw/ai-game-creation/ohmygame-readme.md); [ai-yuren-three-way-pick](../../raw/ai-game-creation/2026-12-05-open-source-one-person-game-studio-three-way-pick.md)
> Updated: 2026-12-11

## Overview

OhMyGame (WhiteTowerAI/ohmygame, Apache-2.0, TypeScript) is an open-source desktop app for making games with AI. Its tagline is "Your own one-person game studio". You describe a game, and the agent:
- writes the design doc
- makes the art
- writes the code
- plays the game to check it works
- publishes it to a shareable link

Design docs, images, video, 3D models and audio sit on one **canvas** next to the code. The project describes itself as in beta.

## Features

- **Agent builds and playtests.** Runs the game in a live preview, plays it, and tries a fix when something breaks.
- **One asset canvas.** AI generation of images, video, 3D models, animation, voices, sound effects and music, all kept on the canvas.
- **Publish to a link.** Games are playable in the browser and listed in the ohmygame.ai Community. Multiplayer games come with rooms, player sign-in, saves and leaderboards.
- **Plugins.** A plugin can teach the agent skills, add tools, panels and project types. Preinstalled plugins cover:
  - Godot, Unity, Unreal Engine
  - Blender, Aseprite, Tiled
  - WeChat and Douyin Mini Games
- **Skills.** Add your own from GitHub, a folder or a ZIP, for every project or for one project only.
- **Bring your own agent or key.**
  - Run it on Claude Code, Codex or OpenCode, or on any of 40+ model providers with your own keys, with no per-run credits.
  - It also works in reverse: your own agent can use the canvas, media generation and playtesting over **MCP**.
  - The repo topics list `pi-agent`, suggesting it also supports the pi coding agent.

## What you can make

- Web games (Phaser, Three.js, React Three Fiber) are the recommended starting point. "General games" can use any engine or stack.
- Web games can be multiplayer, from board and card games to realtime arenas, with no server of your own.
- The team's showcase games: an interactive film, an island builder and a deckbuilding roguelike.

## Platforms, build and privacy

- Downloads: macOS (Apple silicon) and Windows (x64). The Windows build isn't code-signed yet. Intel Mac and Linux are on the roadmap.
- The app ships without a model. On first run you connect a provider or an existing coding agent.
- Build from source: Bun 1.4.5+ and Node.js 22.19+. Run `bun run dev` for the web renderer plus local daemon, or `bun run dev:desktop` for the Electron app. Builds from source send no telemetry.
- Projects and API keys stay local, and you need an account only to publish. Release builds send usage data and crash reports, which you can turn off in Settings → About.
- Contributions branch from `dev`; `main` holds releases.

## Hands-on notes (AI愚人众, 2026-12-05)

A WeChat comparison article recalls the author's own earlier test run:
- **A playable game without opening an editor.** The run took 540 seconds and produced 36 items and a 143-line `index.html` with zero dependencies.
- **Engine plugins take setup.** You have to clone the plugin repo first, which took about 5 minutes in the test, and you still install the engine itself.
- **Playtesting is open-loop.** It plans a batch of inputs, runs them, then looks at the result. It catches a click that does nothing but does not replace a human play-through.
- **Stars.** 2055 at the 11-11 test, 5331 on 12-05.

## Repository facts (as of collection)

- 6094 stars; created 2026-08-11; last push 2026-12-10; Apache-2.0. The OhMyGame name and logo are not covered by the license.

## See Also

- [OpenGame](opengame.md)
- [Game-Anything](game-anything.md)
- [Claude Code Game Studios](claude-code-game-studios.md)
- [AI game creation tools compared](ai-game-creation-tools-compared.md)
