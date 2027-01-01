# 20 free repos for making a game alone, and the three to install first

> Sources: 踩蘑菇的大灰 (WeChat), "一个人做游戏，先别急着买工具：20 个仓库全都免费，先装 3 个就能跑", 2026-12-31 (commentary on someone else's 20-repo list)
> Raw: [2026-12-31-solo-game-dev-20-free-repos-install-three](../../raw/ai-game-creation/2026-12-31-solo-game-dev-20-free-repos-install-three.md)
> Updated: 2027-01-01

## Overview

A solo developer with a game back-end background re-sorts someone else's list of **twenty free open-source repos**, from the bottom of the stack up. The list's creator **installed only three** and took the other seventeen from official docs. They also marked the list as AI-generated. So treat it as **a map, not a ready-to-work kit**. It overlaps heavily with [15 open-source projects for making a game alone](solo-game-dev-15-open-source-projects.md).

| Layer | Repos | In this wiki |
|---|---|---|
| Engines | Godot, Three.js, Phaser, **Rapier** (physics) | — |
| Assets and sound | TRELLIS.2 (image to 3D; 24G of VRAM minimum), pixelfx (244 code-made pixel effects), ACE-Step 1.5 (local music) | [TRELLIS.2](../ai-3d-and-motion/trellis-2.md), [pixelfx](pixelfx.md) |
| Auto play-testing and mods | **Playwright** (runs the game, presses keys, takes screenshots), Universal Modder | [Universal Modder](universal-modder.md) |
| AI drives the editor | MCP for Blender, Unity MCP, Godot AI, Unreal Engine Skills (by Epic) | [mcp-for-blender](../ai-3d-and-motion/mcp-for-blender.md), [Godot AI](godot-ai.md), [Unreal Engine Skills](unreal-engine-skills-for-claude-code.md) |
| Orchestration | Claude Code Game Studios (49 roles, 75 workflows), Awesome GameDev Agent Skills (79 skills, 12 engines), Godogen, OhMyGame, Three.js Game Skills, DSH Game Studio (exports WeChat mini-games), Blender Skills | [CCGS](claude-code-game-studios.md), [Awesome gamedev skills](awesome-gamedev-agent-skills.md), [Godogen](godogen.md), [OhMyGame](ohmygame.md), [Three.js game skills](threejs-game-skills.md), [DSH Game Studio](dsh-game-studio.md), [Blender Skills](../ai-3d-and-motion/blender-skills.md) |

## The three that were actually installed

- **Phaser 4.3.0:** npm installed it in ten seconds, as a 125 MB package. A coin-collecting demo worked.
- **Three.js:** installed in two seconds, 22 MB. A lit scene with a spinning knot and fourteen balls rendered correctly.
- **Rapier:** a 12 MB package. 36 falling balls ran 360 physics steps in 261 ms and stacked in four layers without passing through each other.

## Start with three

- **2D:** Phaser + Rapier + pixelfx.
- **3D:** Three.js + Rapier + ACE-Step.

Finish one playable loop, then add tools. Most licences are MIT or Apache, but **check each one before you sell**.

**The orchestration layer needs a coding agent that supports Skills and MCP.** The list's creator only had WorkBuddy and Doubao installed, so they couldn't test it. The commentator makes WeChat mini-games in [Cocos](../game-engines/cocos-engine.md), which isn't on the list. They tried pixelfx but dropped it because its art style didn't match their game.

## See Also

- [15 open-source projects for making a game alone](solo-game-dev-15-open-source-projects.md)
- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Releasing on Steam: the Steam Direct gates](../game-design-cases/steam-direct-release-gates.md)
- [Five free tools that save video-model credits](../ai-video-creation/five-free-tools-without-video-models.md): includes EasyGame for publishing mini-games
- [Pixel Grove](pixel-grove.md): 44,000 CC0 animated pixel sprites drawn purely in JavaScript (8,800 subjects × 5 styles), with an llms.txt index for agents
- [OpenGameKit](opengamekit.md): 223 local, seeded pixel effects, retro sounds, auto-tiles and rigged sprites with 7 agent skills, CLI and MCP (MIT code)
