# Blender Skills

> Sources: arjun988, blender-skills GitHub README and repository metadata, collected 2026-12-10
> Raw: [blender-skills-readme](../../raw/ai-3d-and-motion/blender-skills-readme.md)
> Updated: 2026-12-22

## Overview

Blender Skills (arjun988/blender-skills, MIT) is a skill pack that turns Cursor, Claude Code, Kiro and Codex into a "Senior Technical Art team". It runs in Blender through a Blender MCP bridge. As of collection: 6668 stars; created 2026-07-05. The skills span modeling, production, technical work, the export pipeline, art styles, horror packs, worlds, moods and gameplay-genre direction.

> **Status: Disputed**
> The README says 95 skills; the GitHub description says 94.

## How it works

- **The `blender-director` skill** analyses a request and chains specialists. For example, a request for a game-ready sci-fi rifle for Unreal Engine (low triangle count, realistic PBR) runs:
  1. hard-surface
  2. uv-workflow
  3. materials
  4. asset-optimization
  5. export-pipeline
- **Install.** Copy `.claude/skills` into your project. The README says a Claude marketplace listing is "currently under review by Anthropic".
- **Documentation** is at blender-skills.vercel.app.

## See Also

- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [AI game creation tools compared](../ai-game-creation/ai-game-creation-tools-compared.md)
- [Scenario for Blender](scenario-blender-plugin.md), a Blender extension with cloud generation and a local MCP server for agents
- [sand3d (Sandflow)](sand3d.md)
- [Astra 3D Studio and a 20-repo open 3D studio stack](astra-3d-studio-and-20-tool-stack.md)
- [Bob](bob.md): single-binary alternative to scripting headless Blender
- [Codex + Blender MCP ghost ship](codex-blender-mcp-ghost-ship.md): a designer's four corrections from poster to 7-second animation
- [blender-anything](blender-anything.md): phone video → measured, editable Blender room with an evidence list
