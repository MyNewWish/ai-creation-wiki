# AnfoGame (longjiahui/ai-godot)

> Sources: AI愚人众 (WeChat), 2026-12-11
> Raw: [Godot AI 工作台 AnfoGame：左边对话改游戏，右边立刻试玩](../../raw/ai-game-creation/2026-12-11-anfogame-godot-ai-workbench-chat-left-play-right.md)
> Updated: 2026-12-11

## Overview

AnfoGame (repo `longjiahui/ai-godot`, MIT, TypeScript) is a Windows-only desktop workbench for Godot. You chat with an agent on the left while the real game runs on the right, so you can play each change with keyboard and mouse straight away.

It embeds the actual Godot game window instead of streaming video. Under the hood it bundles:
- [Godot AI](godot-ai.md)
- the Cline SDK, for the in-app agent
- an optional 3D asset generator (sand3d)

The article covering it describes a very young project:
- created 2026-11-30
- on 2026-12-10: 1 star, 0 forks, 0 issues, 47 commits
- no release or tag

All capability claims are the author's own (README and three spec documents in `docs/specs/`). The article's author did not install or run it.

## How the workbench works

- **Two layers.** A **launcher** manages several projects. It can start a project silently (backend services only, window opened later) and holds a per-project MCP-auth toggle. Starting a project opens the **workspace**: chat on the left, preview on the right.
- **Real window, not a stream.** The preview uses the official `--wid` flag that Godot 4.4 introduced, the same mechanism as the editor's Embed Game. The game process receives the shell window's handle and attaches as an owned top-level window. It stays off the taskbar and has no Alt-Tab entry of its own. The README therefore claims the visuals, input and feel match running the game directly.
- **Features (official claims):**
  - the agent edits GDScript, scenes, input maps and project settings
  - Play/Stop for the whole project or a single scene
  - the agent runs project tests and uses the results to drive the next edit
  - several parallel sessions per project
  - image feedback: drop screenshots or mockups into the chat. Cline SDK limits are 5MB per image encoded, 6MB decoded and 8MB per turn; an oversized image becomes placeholder text.
  - optional procedural 3D assets (GLB / OBJ / STL) with instant preview
  - each project exposes an MCP address that Claude Code or Codex can use to take over the same project
- **The agent sees the game.** `agent-preview.md` (landed 2026-12-04) defines three tools:
  - `snapshot_scene` renders a scene to PNG
  - `snapshot_asset` renders a 3D model to PNG
  - `game_frame` grabs the current running frame

  Godot captures only blank images under `--headless`, so rendering needs a process with a renderer. `game_frame` therefore runs the game, takes a screenshot, then stops it.
- **Stack (DESIGN.md):**
  - Electron shell (electron-vite + Vue 3 + TypeScript), with the launcher and workspace in one bundle
  - a per-project Bun gateway that aggregates tools, with its database at `.anfogame/gateway.db`
  - vendored godot-ai as a submodule pinned at v4.4.2
  - the lightweight agent path of Cline SDK 0.2.2, with model connections you configure yourself

## Setup (README, unverified)

- **Requirements:** Windows 10/11 64-bit, Git, Node.js 22 LTS+, pnpm 10, Bun 1.4+.
- **Install and run:** `git clone`, then `pnpm bootstrap`, then `pnpm dev`. Bootstrap:
  - initialises the godot-ai submodule
  - installs dependencies
  - downloads Godot 4.7.2 to `tools\godot\` (about 82MB, SHA-256 checked, idempotent)

  `pnpm dev` opens the launcher, which is the main window. Closing it quits the app.
- **First run:**
  1. Create a project from the `minimal-2d` template, or register an existing Godot project. The first creation runs asset import and a startup smoke test.
  2. Start the project from its row in the launcher.
  3. Add a model connection under Settings → 连接 (provider, API key, model).

  Keys stay on the machine, encrypted by the OS, in `~/.anfogame/connectors.json`. Project settings live in `.anfogame\` inside the project; global settings live in `~/.anfogame/`.
- **3D assets (optional):** install uv, then run `pnpm sand3d:setup` (a one-time download of about 300MB).
- **External agents:** paste the project's MCP address into Claude Code or Codex. Auth is off by default; turn it on per project, and the change applies from the next launch.

## Limits

- **Windows only.** The FAQ says macOS and Linux are not supported yet, because the preview relies on native Windows window embedding.
- **Tiny and new.** No installer, so it runs from source. Support means filing issues and waiting for the single author.
- **No bundled model.** You bring your own API key and pick the provider and model. There is no recommended setup and no pricing guidance.
- **No third-party reports.** The article checked V2EX, GitHub Issues and the wider web and found only the author's own V2EX launch post.

The article's verdict: AnfoGame shrinks the AI iteration loop from editing and then running the game yourself to seeing each change the moment it lands. That suits small, feel-driven tweaks. Large structural changes and long-term maintenance still need tests and CI; the preview window can't replace them.

## See Also

- [Godot AI](godot-ai.md)
- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [OhMyGame (WhiteTowerAI)](ohmygame.md): another desktop app where the agent playtests in a live preview
