# Godogen

> Sources: htdt (Alex Ermolov), godogen GitHub README and repository metadata, collected 2026-12-10; AI技能图鉴 (WeChat), 从点子到能玩的小游戏，Godogen 能帮什么忙？, 2026-11-28
> Raw: [godogen-readme](../../raw/ai-game-creation/godogen-readme.md); [2026-11-28-godogen-from-idea-to-playable-game](../../raw/ai-game-creation/2026-11-28-godogen-from-idea-to-playable-game.md)
> Updated: 2026-12-27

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

## A worked example (second source)

A WeChat walkthrough (AI技能图鉴) follows a small browser game from start to finish: a top-down alley where a cat carries a box to the door matching its house number, and a doorbell rings when it delivers.

- **Pick the engine.** The HTML guide puts orders and buttons in the page and draws the cat and street on a Canvas. It also covers a quiet trap: browsers start audio only after the player's first click or key press, so audio is switched on in the "start delivery" button.
- **Make the assets with asset-gen:**
  - transparent sprites layered over the map, with several walking poses cycled so the tail sways;
  - separate sound effects for the doorbell and the footsteps;
  - the cat drawn first, then used as a reference image so the boxes and signs share its style.
- **Keep an asset manifest.** Each asset's in-game size, file path and cost go into the project notes. A cute cat image can end up taller than the door, and the size column also tells you how big a replacement must be.
- **Check progress visually.** The agent takes screenshots, which show whether the door numbers are readable, and records clips, which show whether the box follows the cat around corners.
- **Go further with `godogen_assets`:**
  - 3D models from reference images;
  - Blender-built shelves made to exact size;
  - rigged humanoids that walk and run;
  - voice lines with lip sync.
- **Pick an engine by goal.**
  - GDScript Godot projects for desktop games you keep editing in the editor; Bevy for Rust.
  - Babylon.js when you want built-in physics and particles; three.js for fine control of materials and lighting.
  - Godot can also lay out shots and record frame by frame, scene audio included, to make a short film.

## Install

`npx skills add htdt/godogen` puts both skills in `.agents/skills/`, with links from `.claude/skills/`.

## See Also

- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Awesome GameDev Agent Skills](awesome-gamedev-agent-skills.md)
- [15 open-source projects for making a game alone](solo-game-dev-15-open-source-projects.md): the @MarkBaii list mapped to wiki pages, grey-box-first advice
