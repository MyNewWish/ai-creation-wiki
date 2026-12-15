# Godogen

> Sources: htdt (Alex Ermolov), godogen GitHub README and repository metadata, collected 2026-12-10
> Raw: [godogen-readme](../../raw/ai-game-creation/godogen-readme.md)
> Updated: 2026-12-10

## Overview

Godogen (htdt/godogen, MIT) is a set of skills for Claude Code, Codex and Antigravity to build games, plus anything else a game engine renders well, such as video presentations, trailers and interactive 3D. As of collection: 7619 stars; created 2026-02-06.

Its philosophy is deliberately minimal: "The agent is already a capable developer." Godogen does not plan, check the agent's work or decide when it is done. It only supplies building blocks the agent can't work out quickly. The README notes the project moved away from an earlier step-by-step design that had a decomposer, an architect writing `STRUCTURE.md`, an asset planner and so on.

## Two skills

- **engine-guide.** Covers Godot (C# or GDScript), Bevy, Babylon.js, three.js and HTML:
  - how to choose between them
  - a project sketch
  - headless capture to screenshots and video
  - traps that fail without an error
- **asset-gen.** Covers:
  - images and sprites from GPT-Image-2.6
  - textured 3D, rigged and animated humanoids, sound effects and voice, free on an NVIDIA GPU via `godogen_assets`
  - Blender for exact 3D
  - paid APIs for the rest

  Your brief sets the spend. Without a stated budget, the agent asks before its first paid call.

## Install

`npx skills add htdt/godogen` puts both skills in `.agents/skills/`, with links from `.claude/skills/`.

## See Also

- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Awesome GameDev Agent Skills](awesome-gamedev-agent-skills.md)
