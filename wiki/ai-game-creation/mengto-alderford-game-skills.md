# Meng To's agent skills (MengTo/skills): Alderford, Rain Hollow, Room 07 and design-grade pages

> Sources: Meng To, MengTo/skills GitHub README and three SKILL.md files, collected 2026-12-22; 十木木的探索日记 (WeChat), "7天做出带法术的3D游戏，三个AI分工", 2026-12-22; 寅时三刻 (WeChat), "1.2万星开源！设计师给AI的审美库", 2026-12-22
> Raw: [mengto-alderford-game-skills](../../raw/ai-game-creation/mengto-alderford-game-skills.md); [2026-12-22-alderford-7-day-3d-spell-game-three-ais](../../raw/ai-game-creation/2026-12-22-alderford-7-day-3d-spell-game-three-ais.md); [mengto-skills-readme-overview](../../raw/ai-game-creation/mengto-skills-readme-overview.md); [2026-12-22-mengto-skills-designer-aesthetics-library](../../raw/ai-game-creation/2026-12-22-mengto-skills-designer-aesthetics-library.md)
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

## The wider repo (second source)

A second WeChat post (寅时三刻) frames MengTo/skills as **a designer's aesthetics library for AI**. Its target problem is AI-built pages that look like cheap templates: purple-blue gradient cards, stiff rounded corners, flat typography. Meng To founded the design-course platform DesignCode. Per the post, the repo gained 500+ stars in one day to pass 1.25万 (12,500), under MIT. It holds 310 SKILL.md files at the latest commit read.

The README opens with three groups beyond Alderford:

- **Design-grade landing pages.** Each page links to its live site and to separately installable skills:
  - **Exuvia:** a 3D robot follows the cursor and scans the interface while rain drips off glass buttons. Coded with GPT-6.2 Astra.
  - **Folvra:** an ink landscape revealed on hover. Designed with Seedream 5.0 Pro, with transparent layers from Seedream 5.5.
  - **Saltmere:** 3D instruments and a crane that dissolves into particles. A prototype took 30 minutes; the finished page took **about 20 hours of agent time over four days**.
  - **Cloud Pass:** an endless Three.js motorbike ride.
- **Rain Hollow.** A Diablo-inspired dungeon game built with Astra 6.3, with three skills:
  - Game Bosses: four fights, including a chain you can dodge, block or stop with a gate.
  - Video to Animations: a five-second clip becomes a playable throw.
  - Procedural Dungeons: five floor types, with every path tested.

  Like Alderford, it used Muse Video 2 to study boss motion before rebuilding the attacks in Three.js.
- **Room 07.** Five Three.js skills, each with a working example:
  - a cyberpunk room lit by a warm lamp and a passing train;
  - readable 3D books whose pages turn without stretching the print;
  - a cartridge you can lift and turn 360°;
  - retro consoles and a CRT PC;
  - an animated station sign.

The post's three limits:

1. The skills raise the **floor**, but a polished page still takes many hours of agent work, not a 30-second prompt.
2. Heavy Three.js is wasted on news sites and admin back-ends.
3. **Install only the one or two skills you need**, not all of them, so they don't crowd the context.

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
- [Agent-skill supply-chain attacks](../ai-coding-agents/agent-skill-supply-chain-attacks.md): poisoned skills.sh packages, the AI-Hulud worm and leaked settings.local.json; how to vet a skill
