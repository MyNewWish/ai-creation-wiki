# Cocos Creator + MCP: have the AI build the stage, not paint a canvas

> Sources: 小游码匠 (WeChat), "AI开发游戏，真正的做法其实是这样的！", 2026-11-21
> Raw: [2026-11-21-cocos-creator-mcp-ai-builds-the-stage](../../raw/ai-game-creation/2026-11-21-cocos-creator-mcp-ai-builds-the-stage.md)
> Updated: 2026-12-26

## Overview

A Cocos Creator developer argues that most AI-written Cocos games skip the **stage**, the scene of nodes, sprites and components you can see and edit in the editor:

- The agent hangs one script (such as `GameRoot`) on the Canvas root and **generates the whole game at runtime from code**.
- The game runs, but the editor can no longer touch it. There are no nodes to select, no sprites to swap, and often shapes drawn with the Graphics component.
- Every change then has to go back through chat. That drifts from the project, burns tokens and raises the total cost.

The fix is to let the agent drive the **editor itself through MCP**, so it builds the stage the way a person would and the game stays editable by hand, especially its animation and art.

## The setup

1. **Install an MCP server extension in Cocos Creator.** The editor's extension store has several. The author used a free one, **Cocos-Mcp-Server**, and started it from its panel. The post names no author or repository for it.
2. **Point the agent at it.** In Cursor, add an MCP entry `"cocos-creator": { "url": "http://localhost:3000/mcp" }`. Other MCP clients work too; the post names Tencent WorkBuddy.
3. **Hand over the design document.** The demo is a plane shooter. Its product document went into the chat, and Cursor was given everything: animation, art, UI, code, music and effects. It chose its own models and generated the sprites, UI images and effects.

Through MCP the agent creates nodes, adds Sprites, sets up physics, materials and shaders, and lays out UI. You can **watch it work the editor panels like a person**.

## Why it matters

- **Editable output is the real deliverable.** After the run, the stage holds real nodes, components and shader properties. When the UI disappoints, you swap a resource in the editor instead of prompting again.
- **Same lesson as Blender.** The [Codex + Blender MCP ghost ship](../ai-3d-and-motion/codex-blender-mcp-ghost-ship.md) case makes the same point in 3D: ask for a project you can open and change, not just a picture or a running build.
- **Engine choice.** The [eight-stage workflow](eight-stage-ai-game-workflow.md) argues for keeping rules separate from presentation. Building the stage in the editor while scripts hold the logic is that split, using Cocos's own scene system.

## Caveats

- This is a single tutorial with screenshots and no code. The quality of "Cocos-Mcp-Server" depends on which store extension you install.
- An agent left to pick models for art, music and effects will vary in quality. The post expects the human to fix the art on the stage afterwards.

## See Also

- [Cocos Engine](../game-engines/cocos-engine.md)
- [OpenGame](opengame.md)
- [Godot AI](godot-ai.md): MCP-driven work in another editor
- [Codex + Blender MCP ghost ship](../ai-3d-and-motion/codex-blender-mcp-ghost-ship.md)
- [Four platforms for solo AI games](../game-design-cases/four-platforms-for-solo-ai-games.md)
- [Codex + UE5 over MCP](codex-ue5-mcp-workflow.md): blind selection test, camera first, acceptance tests in the running game
