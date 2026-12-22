# Three.js Game Skills

> Sources: Majid Manzarpour, threejs-game-skills GitHub README and repository metadata, collected 2026-12-10
> Raw: [threejs-game-skills-readme](../../raw/ai-game-creation/threejs-game-skills-readme.md)
> Updated: 2026-12-22

## Overview

Three.js Game Skills (majidmanzarpour/threejs-game-skills, MIT) is a shared pack of **ten skills** for Codex, Claude Code and Antigravity, for building polished Three.js browser games. As of collection: 3633 stars; created 2026-06-14.

## How it works

- **Director skill.** You name `threejs-game-director` and it routes phase by phase to the other skills:
  - gameplay
  - graphics and VFX
  - UI
  - debug/profile
  - QA/release
  - 3D, image and audio generation
- **Bundled materials:**
  - a drop-in TypeScript VFX starter kit
  - a Vite + TypeScript + Three.js scaffold
  - helper scripts for QA, which checks production builds, real input, screenshots, canvas pixels and viewports
- **Optional paid APIs:**
  - `TRIPO_API_KEY` for 3D models, rigging and retargeting
  - `GEMINI_API_KEY` for images
  - `ELEVENLABS_API_KEY` for SFX, music and voice

  Without keys the director falls back to procedural/local assets.
- **Demos** include Neon Ridge Drift, Championship Snooker Arena and Starship Dogfight, playable on Netlify.

## See Also

- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Godogen](godogen.md)
- [img2threejs](../ai-3d-and-motion/img2threejs.md)
- [AAAWorld](aaaworld.md)
- [Three.js skill VFX in xianmen](../game-engines/threejs-skill-vfx-xianmen.md): ninety GLSL spells from one ability-class engine
- [Ten popular agent skills for making small games](ten-popular-game-skills.md): ranked shortlist incl. game-feel and threejs-game-ui-designer
- [Alderford game skills](mengto-alderford-game-skills.md): video-to-three.js spell VFX, multipart Tripo3D rigs, AAA visual QA loop
- [Eteru-ThreeJS-VFX](../game-engines/eteru-threejs-vfx.md): three.js spell-effect studio and catalogue
