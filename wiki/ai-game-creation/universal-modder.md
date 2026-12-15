# Universal Modder

> Sources: rehan-remade, universal-modder GitHub README and repository metadata, collected 2026-12-10
> Raw: [universal-modder-readme](../../raw/ai-game-creation/universal-modder-readme.md)
> Updated: 2026-12-10

## Overview

Universal Modder (rehan-remade/universal-modder, MIT, Python) lets a coding agent **mod almost any PC game you own**. It is a set of skills, the fal MCP server and a `um` CLI. As of collection: 10143 stars; created 2026-09-30.

The agent:
1. identifies the game and its engine
2. picks a modding route
3. reads the real code
4. builds the mod
5. generates art, 3D and sound
6. tests the mod in the running game
7. cuts a video
8. writes down what it learned for the next agent

## How it works

- **The mod-any-game loop:**
  1. search the knowledge base
  2. recon, then pick a route
  3. set up a safe lab with saves backed up
  4. read the actual code
  5. build one working slice
  6. generate assets
  7. and onward
- **Example prompts from the README:**
  - homing missiles and a nuke for Terraria
  - an Age of Empires II civilization
  - Minecraft inside GTA V
  - the Halo Warthog in Minecraft
- **Agents.** Installs as a plugin for Claude Code, Codex, Gemini CLI, VS Code/Copilot, Cursor and OpenCode, or as skills only via `npx skills add`.
- **Assets:**
  - **fal:** needs `FAL_KEY` or fal's OAuth relay. `um fal key set` stores the key in the desktop keyring or an owner-only file.
  - **Local images:** `um comfy` uses a local ComfyUI.
  - **Other paid services:** Sprixen and Voidless.
- **Requirements.** Git, Python 3.10+ and ffmpeg, plus Blender for 3D-to-sprite renders.

## See Also

- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Open source games list](../open-source-games/open-source-games-list.md)
