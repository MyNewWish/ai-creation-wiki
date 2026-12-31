# Godot AI

> Sources: hi-godot, godot-ai GitHub README and repository metadata, collected 2026-12-10; AI愚人众 (WeChat), 2026-12-11
> Raw: [godot-ai-readme](../../raw/ai-game-creation/godot-ai-readme.md); [ai-yuren-anfogame](../../raw/ai-game-creation/2026-12-11-anfogame-godot-ai-workbench-chat-left-play-right.md)
> Updated: 2026-12-31

## Overview

Godot AI (hi-godot/godot-ai, MIT, GDScript + Python server) is an editor add-on plus MCP server. It connects Claude Code, Codex, Cursor and other MCP clients to a **live Godot editor**. Its 46 tools and 120+ operations cover:
- building scenes
- editing nodes and scripts
- wiring signals
- configuring UI, materials, animation, particles, cameras and environments

The README claims "21,000+ monthly active installs" and "30M+ tool calls in the last three months". As of collection: 4026 stars; created 2026-04-12.

## Setup

- **Requirements:** Godot 4.7+ and uv, which runs the Python server.
- **Install:** get the add-on from AssetLib or a GitHub release, then enable it under Project Settings → Plugins.
- **Connect clients:** the dock configures 26 clients (Claude Code, Codex, Cursor, VS Code, Antigravity, Gemini CLI, Hermes Agent…). v4 clients connect through `godot-ai attach` over stdio.

## Notes

- GDScript is fully supported: parse-validated and hot-reloaded. C# is text-only.
- **Bundled by other tools.** [AnfoGame](anfogame.md) vendors godot-ai as a git submodule pinned at v4.4.2 inside its Windows workbench.
- **Configure** removes existing `godot-ai` entries from every scope before writing, which can modify a checked-in `.mcp.json`.

## See Also

- [AnfoGame](anfogame.md)
- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Unreal Engine Skills for Claude Code](unreal-engine-skills-for-claude-code.md)
- [Cocos Creator + MCP, stage first](cocos-creator-mcp-stage-first.md): the same editor-driving idea in Cocos
- [15 open-source projects for making a game alone](solo-game-dev-15-open-source-projects.md): the @MarkBaii list mapped to wiki pages, grey-box-first advice
- [20 free repos for making a game alone](solo-game-dev-20-free-repos.md): engines, assets, play-testing and agent layers; install three first (Phaser/Three.js + Rapier + pixelfx/ACE-Step)
