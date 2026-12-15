# Unreal Engine Skills for Claude Code (Epic Games)

> Sources: Epic Games, unreal-engine-skills-for-claude-code-plugin GitHub README and repository metadata, collected 2026-12-10
> Raw: [unreal-engine-skills-for-claude-code-readme](../../raw/ai-game-creation/unreal-engine-skills-for-claude-code-readme.md)
> Updated: 2026-12-10

## Overview

This is Epic Games' **official** Claude Code plugin (EpicGames/unreal-engine-skills-for-claude-code-plugin, MIT), published in Anthropic's `claude-plugins-official` marketplace. As of collection: 2140 stars; created 2026-06-08.

It drives the Unreal Editor over MCP. Hundreds of tools are exposed via Unreal's ToolsetRegistry across 30+ toolsets, including actors, Blueprints, materials, Niagara, Control Rigs, Sequencer, State Trees, widgets and the Gameplay Ability System.

## Contents and setup

- **Skill:** `unreal-mcp`.
- **Hook:** a bash `SessionStart` hook that tells Claude the repo is an Unreal project.
- **Editor requirements:** enable the **ModelContextProtocol** and **AllToolsets** editor plugins, then run `ModelContextProtocol.StartServer`. The server listens on port 8000 at `/mcp`.
- **No static `.mcp.json` ships.** Generate one with `ModelContextProtocol.GenerateClientConfig ClaudeCode`.
- **Tool search.** It is on by default: three meta-tools (`list_toolsets`, `describe_toolset`, `call_tool`) let Claude discover toolsets on demand.
- **Optional proxy.** Keeps the MCP session open across editor restarts.

## Security warnings (from the README)

- "Localhost is not a trust boundary": any process running as the same user can connect.
- `execute_tool_script` runs arbitrary Python inside the editor.
- `--dangerously-skip-permissions` removes the per-tool approval gate.
- Save and commit before long MCP-driven sessions, because tools can mutate or delete VCS-tracked assets.

## See Also

- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Godot AI](godot-ai.md)
