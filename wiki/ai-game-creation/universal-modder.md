# Universal Modder

> Sources: rehan-remade, universal-modder GitHub README and repository metadata, collected 2026-12-10; AI深思智汇 (WeChat), "universal-modder让agent 给 PC 游戏做 MOD", 2026-10-26
> Raw: [universal-modder-readme](../../raw/ai-game-creation/universal-modder-readme.md); [2026-10-26-universal-modder-ten-step-loop](../../raw/ai-game-creation/2026-10-26-universal-modder-ten-step-loop.md)
> Updated: 2026-12-27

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

## The full ten-step loop (AI深思智汇 write-up)

A WeChat write-up gives all ten steps of the loop:
1. search the knowledge base for precedent;
2. recon the engine and version;
3. set up a safe lab, backing up saves first;
4. read the actual code;
5. build a minimal working slice;
6. generate art, 3D and sound with fal;
7. verify in the real game;
8. record;
9. package;
10. write a **field note** for the next agent.

The `knowledge/` folder holds these field notes, pinned to the exact game version and engine facts, so each mod makes the next one easier.

- **Ground rules.** The contribution rules ban game files, decompiled dumps and cheats. You need a game you own.
- **Size.** The repo is about 34 MB.
- **Who it suits:** people who own a game and want an agent to take over the repetitive work.
- **Assets** default to fal (an API key), or local ComfyUI instead.

## See Also

- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Open source games list](../open-source-games/open-source-games-list.md)
- [15 open-source projects for making a game alone](solo-game-dev-15-open-source-projects.md)
