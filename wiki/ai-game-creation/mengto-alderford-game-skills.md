# Alderford game skills (Meng To): spell VFX, multipart rigs and visual QA for three.js

> Sources: Meng To, MengTo/skills GitHub README and three SKILL.md files, collected 2026-12-22; 十木木的探索日记 (WeChat), "7天做出带法术的3D游戏，三个AI分工", 2026-12-22
> Raw: [mengto-alderford-game-skills](../../raw/ai-game-creation/mengto-alderford-game-skills.md); [2026-12-22-alderford-7-day-3d-spell-game-three-ais](../../raw/ai-game-creation/2026-12-22-alderford-7-day-3d-spell-game-three-ais.md)
> Updated: 2026-12-22

## Overview

Meng To spent 7 days building *Alderford*, an isometric action RPG in three.js. They then published the lessons as three agent skills in their MIT repo **MengTo/skills**, in the README section "Alderford game skills". The repo holds about 310 skills in total; the others cover pixel games, driving games, landing pages and video editing.

A WeChat post frames the build as **three AIs splitting the work**:

| Part | Who made it | How |
|---|---|---|
| Game body and combat | a coding model | writes the Three.js |
| Spell effects | a video model, then code | Muse Video 2 renders the spell first; the agent rebuilds it in three.js from that clip |
| Characters | a 3D generator | Tripo3D assets, rigged as separate parts and imported |

The skills install in Codex, Claude Code and Cursor. **Only the skill files are open; the game itself is not.** The post advises practising on a small scene before starting a big project.

## The three skills

### 1. Game VFX

Purpose: "Study a spell in Muse Video 2, then build it in three.js." The headline example is lightning that travels through water and hits only the creatures standing in it.

- **Start from a fight someone can lose.** Write in one sentence what the player can do. The Alderford example: put water under a pack of wolves, wait for the last one to step in, then shock them all with one cast.
- **Let the simulation decide the hit once.** Each resolved event gets an identity, time, cause, surface, world point and the actors it affected. The effect, animation, audio and HUD all read that one result.
- **Video as motion study, not pixels.**
  - The skill measures the clip with `ffprobe`: frame times, then landmarks such as first glow, first contact, broadest spread and decay.
  - Each landmark maps to a live parameter.
  - Worked example: a flash from frame 19 to just before frame 22 of a 30 fps clip lasts 100 ms, which is six frames at 60 Hz.
- **Build in passes.**
  1. Start with a single unlit silhouette.
  2. Add the material, then local light, then secondary motion.
  3. If a layer hides the target, remove it.
- **Reference files** cover contact and timing, reactive surfaces (water conducts, ice breaks), spell recipes, impacts for the 12 Alderford creature variants, render budgets, and replay checks. There are runnable Node scripts as well (`water.mjs`, contact audit).

### 2. Character Rig

Purpose: rig Tripo3D characters as separate parts. The examples: keep a sword in its grip, fit a troll's armour, and plant eight spider feet on a staircase.

- **Fix the foundation first.** A wrong bind gives a bad rest pose, and a wrong root speed gives sliding feet. "Fixing" either with a longer cape only hides it from one angle.
- **One pose pipeline** runs in both the game and the inspector.
- **A symptom table** pairs each failure with a first test and a repair. For example:
  - Armour floating on a turn: lock the spine and rotate only the shoulder.
  - Spider feet dragging: stagger diagonal groups and keep the plant anchors.
  - Two clones freezing together: isolate their skeletons and mixers.

### 3. AAA Realism Persistence

Purpose: "Play the same encounter, compare frames and fix what still looks wrong."

The loop has seven steps:

1. **Capture** frames and clips with a matched seed and camera.
2. **Rank** the flaw that most changes what a player sees or can do.
3. **Predict** one cause and an observation that would disprove it.
4. **Implement** the fix in the system that owns the flaw.
5. **Compare** the result against a control shot.
6. **Escalate** to a different experiment after two failed tweaks.
7. **Continue** by trying to break the result.

It names things that do **not** count as done: a finished build, a pretty still, a line count, and a score the agent gave itself.

## Why it matters

- **Video-to-code VFX** is the transferable idea. A video model is good at showing what a spell should look like, and a coding agent can then measure the clip and rebuild it procedurally. The [xianmen spell effects devlog](../game-engines/threejs-skill-vfx-xianmen.md) solves the same problem by hand-tuning in Three.js.
- **The skills are written as QA discipline, not recipes.** All three insist on replaying the same encounter and gathering evidence before calling something fixed. The [Three.js Game Skills](threejs-game-skills.md) pack and the [ten popular game skills](ten-popular-game-skills.md) are closer to feature checklists.

## See Also

- [Three.js Game Skills](threejs-game-skills.md)
- [Ten popular game skills](ten-popular-game-skills.md)
- [Awesome gamedev agent skills](awesome-gamedev-agent-skills.md)
- [Three.js spell VFX devlog (xianmen)](../game-engines/threejs-skill-vfx-xianmen.md)
- [img2threejs](../ai-3d-and-motion/img2threejs.md)
- [Sac's Little Prince AI 3D game workflow](sac-little-prince-ai-3d-game-workflow.md): another Tripo-based pipeline
- [Codex + Blender MCP ghost ship](../ai-3d-and-motion/codex-blender-mcp-ghost-ship.md): similar visual QA in Blender
- [Eteru-ThreeJS-VFX](../game-engines/eteru-threejs-vfx.md): a ready-made spell library with a 24-tool MCP server
