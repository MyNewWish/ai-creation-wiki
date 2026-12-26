# Managing AI like a studio: a solo dev's 12-role "wuxia studio" of Codex and Gemini skills, task board and release notes

> Sources: 角落里的AI世界 (WeChat), "让AI开发游戏，比创意更重要的是管理学：我让 Codex 和 Gemini 给我搭了个 12 人“武侠工作室”", 2026-12-18
> Raw: [2026-12-18-twelve-role-ai-wuxia-studio](../../raw/ai-game-creation/2026-12-18-twelve-role-ai-wuxia-studio.md)
> Updated: 2026-12-26

## Overview

A solo developer making a **wuxia roguelike tactics game in Godot** found that the bottleneck wasn't code or ideas but **management**. They work mainly with Codex and Antigravity (Gemini), plus Jimeng, LibTV, Midjourney and Cursor. Their conclusion: the faster AI writes code, the faster the project spins out of control. Code and art mixed in one chat broke each other: a dialogue-UI fix knocked a finished level's camera off. Two agents also couldn't tell which files the other had changed, or which images were references and which were discarded drafts.

## Step 1: one shared task board

- **The board.** A **Feishu multi-dimensional table**, connected through the Feishu CLI, holds over 100 development tasks plus an operations table for dev-log copy, assets, covers and platform stats.
- **Before work,** each agent checks the board and the local task cards: is the task claimed, are its dependencies done, which directories may it touch?
- **After work,** it fills in in-game screenshots, test logs and file paths, then sets the task to **awaiting acceptance** for the human producer.

## Step 2: twelve roles, each a skill

The developer gave each role a wuxia code name and made it a **repository skill** (`.agents/skills/`). Each skill hard-codes four things:
1. which spec documents to read first;
2. **which folders it may change**;
3. how to do the work;
4. **which acceptance command must pass** before handing in.

The roles cover operations and social media, writing, Godot scenes and pathfinding, stats and combat rules, the main loop and saves, HUD and dialogue UI, portraits and card art, pixel characters and frame animation, 3D assets (Seed3D and Blender), ink shader, VFX and camera, audio, and QA (Win/Mac regression, deterministic replay, playtest acceptance).

Invoking one is a one-liner, such as asking the pixel-art role for a monk's walk frames. Skills don't sit in the context until called. **One full-stack AI contractor became twelve specialists working to spec.**

## Step 3: lab areas, daily logs, versioned slices

- **Isolated lab folders** (`labs/001-combat/`). A Windows PC and a MacBook syncing through a NAS kept overwriting each other's work, and Git branches didn't stop same-path two-way writes. Now each experiment copies the latest stable build into its own folder and merges only after a backup and comparison.
- **A daily progress log.** One line per role per day, newest first: tool, role and skill, task number, what was done, and what's blocking. The agents append their own lines.
- **Release notes with versioned playable slices,** such as `INN-20261218.1` (inn), `BTL-20261218.1` (battle) and `MAP-20261218.1` (world map), each launchable on its own.

## Takeaways

- **Scope every agent.** Give each one a scope (folders), an entry point (docs to read) and an exit test (an acceptance command), so parallel agents stop trampling each other.
- **Make acceptance visible.** Screenshots and logs attached to a task card let one human review a lot of agent output. This is the same lesson as the acceptance tests in [Codex + UE5 over MCP](codex-ue5-mcp-workflow.md) and [GPT-Ada game-dev lessons](gpt-ada-game-dev-lessons.md).
- **Ship in slices.** Versioned, independently launchable slices make playtesting and rollback easy.

## See Also

- [Don't generate the whole game first: an eight-stage AI game workflow](eight-stage-ai-game-workflow.md)
- [Codex + UE5 over MCP](codex-ue5-mcp-workflow.md)
- [GPT-Ada game-dev lessons](gpt-ada-game-dev-lessons.md)
- [Alma](../ai-coding-agents/alma.md)
- [nb3-pixel-character-craft](nb3-pixel-character-craft.md)
