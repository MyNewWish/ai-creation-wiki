# Codex + Unreal Engine 5 over MCP: check it sees the editor, fix the camera first, define acceptance tests

> Sources: 白泽软件开发 (WeChat), "如何使用 Codex + UE5 自动开发游戏", 2026-12-26
> Raw: [2026-12-26-codex-ue5-mcp-workflow](../../raw/ai-game-creation/2026-12-26-codex-ue5-mcp-workflow.md)
> Updated: 2026-12-26

## Overview

This is a short, practical recipe for letting **Codex drive Unreal Engine 5** through the engine's **Unreal MCP plugin**, using a portrait botanical-garden game's home screen as the example.

## 1. Connect, then prove it can see the editor

- **Connect.** In UE 5.9, enable the Unreal MCP plugin and the tool sets you need, start the local service, and add its address to the project's `.codex/config.toml`. The default is `http://127.0.0.1:8000/mcp`. What Codex can do, such as reading the scene, placing objects or creating Blueprints, depends on which tools you enable.
- **A blind test before any edits.** Select a tree *without naming it* and ask Codex which object is selected. Then select the rock next to it and ask again. If both answers match the editor, Codex is reading the live selection and can be trusted to act.

## 2. Fix the player's camera before building the world

If the AI plants a forest first and the camera comes last, the opening screen can be all canopy. Instead:
1. **Block out the shot.** Ask for a separate home level with a **fixed 9:16 camera** and three coloured blocks marking the pond (bottom-left), the big tree (bottom-right) and the clearing (centre).
2. **Look through the player's eyes.** Run the game and **screenshot the player's view**.
3. **Adjust, then dress.** Move the blocks, then replace them with grass, shoreline and distant hills.

This is the same "stage first" lesson as [Cocos Creator MCP](cocos-creator-mcp-stage-first.md) and the [ghost-ship Blender case](../ai-3d-and-motion/codex-blender-mcp-ghost-ship.md).

## 3. Make it test its own work

- **Test the UI in the running game.** The home screen has **192 widgets**, too many to click through by hand. Codex triggered the mode buttons inside the running game (normal, then challenge, then normal), read back the page index each time (**0, 1, 0**), scrolled both menus and restored them. Combat wasn't hooked up yet.
- **Write the acceptance test up front.** That's what the author found most worth time. For example, for an automatic door: it opens as the character approaches and closes as they leave; run it twice, and on the second run **stand in the doorway** to check it doesn't crush the character. Then Codex knows both what to build and how to check it.

The same idea appears as acceptance checklists in [GPT-Ada game-dev lessons](gpt-ada-game-dev-lessons.md).

## See Also

- [Cocos Creator MCP: stage first](cocos-creator-mcp-stage-first.md)
- [MCP for Blender](../ai-3d-and-motion/mcp-for-blender.md)
- [GPT-Ada game-dev lessons](gpt-ada-game-dev-lessons.md)
- [Gamer (miHoYo)](gamer-mihoyo-game-agent.md)
- [12-role AI wuxia studio](twelve-role-ai-wuxia-studio.md): managing several agents with a shared board and acceptance evidence
