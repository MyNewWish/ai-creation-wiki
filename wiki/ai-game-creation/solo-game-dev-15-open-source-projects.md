# 15 open-source projects for making a game alone (the @MarkBaii list), mapped to this wiki

> Sources: 白泽软件开发 (WeChat), "一个人做游戏，15 个开源项目全配齐了", 2026-12-25 (list credited to @MarkBaii on X)
> Raw: [2026-12-25-solo-game-dev-15-open-source-projects](../../raw/ai-game-creation/2026-12-25-solo-game-dev-15-open-source-projects.md)
> Updated: 2026-12-31

## Overview

A list to **hand to Codex or Claude Code** when making a game alone. It covers 15 projects in three groups, given by name only. Most already have pages in this wiki, linked below. The list's author suggests starting with **02, 04 and 01**, and warns against installing all 15 at once.

| # | Project | Job | In this wiki |
|---|---|---|---|
| 01 | Claude-Code-Game-Studios | One idea to design doc and playable prototype; 49 AI roles (design, code, art, QA) | [page](claude-code-game-studios.md) |
| 02 | awesome-gamedev-agent-skills | 82 skills, down to jump feel | [page](awesome-gamedev-agent-skills.md) |
| 03 | universal-modder | Mods for games you own | [page](universal-modder.md) |
| 04 | Godogen | Picks an engine, builds scenes, makes assets | [page](godogen.md) |
| 05 | OpenGame | Templates; swap art, change mechanics | [page](opengame.md) |
| 06 | unity-mcp | Build scenes and place objects in Unity | — |
| 07 | godot-ai | Attach scripts to nodes in Godot | [page](godot-ai.md) |
| 08 | Unreal Engine Skills (Epic) | Blueprints, materials, particles | [page](unreal-engine-skills-for-claude-code.md) |
| 09 | DSH Game Studio | Also exports WeChat mini games | [page](dsh-game-studio.md) |
| 10 | mcp-for-blender | AI modelling in Blender | [page](../ai-3d-and-motion/mcp-for-blender.md) |
| 11 | blender-skills | Lighting and materials | [page](../ai-3d-and-motion/blender-skills.md) |
| 12 | scenario-labs/skills | Textures and 3D assets (some services paid) | [Scenario Blender plugin](../ai-3d-and-motion/scenario-blender-plugin.md) |
| 13 | ACE-Step 1.5 | Game music | — |
| 14 | Playwright | Simulate key presses, screenshot-test web games | — |
| 15 | guizang-game-skill | 3D web games, demo 《雾锁山门》 | — |

## The advice worth keeping: grey boxes first

**Test the mechanic with grey boxes before buying any assets.** The post's example is a rooftop-parkour game starring an orange cat with a fish:
1. Have Codex build just two platforms. Hold to charge, release to make a small cube jump.
2. Watch friends play. If they fall a dozen times and still hit restart, the mechanic works.
3. Only then swap the cube for the cat.

This is the same prove-the-fun-first rule as the [20-minute prototype](twenty-minute-prototype-vs-five-year-game.md) and [ten hit mini-game mechanics](../game-design-cases/ten-hit-mini-game-mechanics.md).

## Caveats

- **Names only.** The post gives no links, and the repos marked "—" were not checked here. Search for the official repository.
- **Every skill and MCP server runs code on your machine.** See [Agent-skill supply-chain attacks](../ai-coding-agents/agent-skill-supply-chain-attacks.md).

## See Also

- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Claude Code Game Studios](claude-code-game-studios.md)
- [Godogen](godogen.md)
- [The 20-minute prototype vs the five-year game](twenty-minute-prototype-vs-five-year-game.md)
- [DeepSeek Harness beyond coding: six plugins](../ai-coding-agents/dsh-six-non-coding-plugins.md)
- [The 20-minute prototype vs the five-year game](twenty-minute-prototype-vs-five-year-game.md): includes four playtest rules (don't explain, don't intervene, find sticking points, one change at a time)
- [Agent Sprite Forge](../ai-3d-and-motion/agent-sprite-forge.md): agent skills for full 2D move sets, maps and single-HTML playable games from one request
- [20 free repos for making a game alone](solo-game-dev-20-free-repos.md): engines, assets, play-testing and agent layers; install three first (Phaser/Three.js + Rapier + pixelfx/ACE-Step)
