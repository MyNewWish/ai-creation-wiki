# DSH Game Studio

> Sources: ZSeven-W, dsh-game-studio GitHub README and repository metadata, collected 2026-12-10
> Raw: [dsh-game-studio-readme](../../raw/ai-game-creation/dsh-game-studio-readme.md)
> Updated: 2026-12-27

## Overview

DSH Game Studio (ZSeven-W/dsh-game-studio, MIT, JavaScript) is a plugin that makes a small 2D or 3D game from one sentence. It shows the game in a live sidebar inside **DeepSeek Harness (DSH)**, and also works as a standalone MCP plugin for Codex, Claude Code, Claude Desktop, Antigravity and Grok CLI. As of collection: 1208 stars; created 2026-11-05.

## Features

- **Two templates:**
  - `collector`: a 2D top-down game
  - `voxel`: a 3D voxel world built on three.js

  The agent reshapes the template into the game you described.
- **AI art per slot.** Uses the OpenAI image API or the Codex CLI, behind an approval card that shows the expected cost.
- **Headless playtests** (`game_studio_playtest`) report phases, score, fps, errors and screenshots.
- **Version history** with full restore.
- **Export:**
  - a one-file offline HTML game
  - a `< 4.00 MB` WeChat Mini Game package, with upload to WeChat DevTools
  - a temporary LAN or Cloudflare-tunnel share link
  - publishing to GitHub Pages via your `gh` CLI
- **Sandboxing.** Games run in a sandboxed iframe that blocks network access.

## Measured results

The README reports tests on DeepSeek-V4.1-Flash, each game from one sentence in a fresh session:
- **Collect-and-dodge games:** 10 of 10 were playable on the first try, at a median of about 14 minutes.
- **Other genres:** 10 others (match-3, tower defense, rhythm, racing…) were all playable, at a median of about 26 minutes.

## Requirements

DSH `0.2.1` or later, Node.js `24.11` or later, and Chrome or Edge for playtests.

## See Also

- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [OpenGame](opengame.md), which also exports to mini-game platforms
- [dsh-image-gen](../ai-video-creation/dsh-image-gen.md): image-generation plugin for the same DeepSeek Harness host
- [Six video plugins for DeepSeek Harness](../ai-video-creation/deepseek-harness-video-plugins.md): video-side plugins for the same host
- [DeepSeek Harness beyond coding: six plugins](../ai-coding-agents/dsh-six-non-coding-plugins.md): Windows control, Blender, decks, images, content ops, games
