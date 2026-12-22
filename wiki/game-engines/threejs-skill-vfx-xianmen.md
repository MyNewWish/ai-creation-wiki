# Three.js skill VFX in xianmen: ninety spells from one engine

> Sources: 开发者全栈之路 (WeChat), ThreeJS Web游戏开发日志03-关于在web端如何实现酷炫技能特效, 2026-12-20
> Raw: [2026-12-20-threejs-web-game-devlog-03-skill-vfx](../../raw/game-engines/2026-12-20-threejs-web-game-devlog-03-skill-vfx.md)
> Updated: 2026-12-22

## Overview

The third dev log of xianmen, a Three.js web game, takes apart its spell effects. The skill designer's "elemental sandbox" holds about ninety skills. The author looked at seven: an ice wall, a meteor, a light pillar, an ice ring, a rain of light, a light tube and a water-prism wall. They look nothing alike, but all seven share one cast entry, one phase machine and one set of particle buffers.

The key point is that **these effects are computed every frame, not played back**. JS decides only when an effect starts, where from and how far it goes. Thickness, cracks, frost lines, rim light and trail fade are all computed in fragment shaders.

No AI tooling is mentioned. The article is here as a reference architecture for web-game VFX, for anyone asking an agent to build spells in [three.js](../ai-game-creation/threejs-game-skills.md).

## Where the engine came from

The author did not write the engine. They vendored three complete reference projects and ported them:

| Reference project | What it was | Now in xianmen |
|---|---|---|
| elemental-sandbox (three 0.185.1) | ninety skills, scene, HUD, parameter editor | `runtime/elemental`, 137 TS files |
| LinearAbilityExtThreeJS (three 0.185.1) | seven hand-written skills | `runtime/linear` + LinearSkillBridge |
| ultra-elements (three 0.186.1) | twenty-nine skills with their own renderer, sky, arena and post-processing | `runtime/ultra` + recipe snapshots |

**The porting rule is line-for-line fidelity.** Algorithms, shaders, numbers and the cast lifecycle are unchanged. File-level `@ts-nocheck` locks the internals, and only the external boundary is retyped. The cost is that internal bugs go unreported. The gain is that each port can be compared frame by frame with the original.

All real changes sit outside that boundary:

1. Aligning with the game's three 0.187. The version gap silently broke some shaders and post-processing nodes.
2. Attaching each runtime to the game's scene, camera and terrain, instead of letting it run its own renderer.
3. Turning editor drafts into publishable bindings with damage, cooldown, mana, range and hit mode.
4. Merging all three sources into one skill tree, publish dialog and key set.

## One engine, many skills

- **The ability-class pattern.** There are 16 ability classes. Each implements the hooks `createShaders`, `createParticles`, `onSpawn`, `onTravel`, `onImpact` and `onFade`. The base class handles the phase machine, the advancing front, dynamic lights and returning objects to their pools. **A new skill is one new file plus one parameter block.**
- **Flat parameters plus derive.** Parameter blocks hold only numbers, booleans and `#rrggbb` strings, with no nesting. `derive(base, overrides)` deep-copies a block and applies the overrides. 74 derive calls turned six hand-written seed skills into ninety. One example, the light-tube skill 圣咏射线, is the beam skill with range 30, speed 90, radius 1.9 and a 1.2 s fade, and no new code.
- **Building blocks that combine freely:**
  - 16 generation methods;
  - 2 aim shapes (line and area);
  - 11 material modules (ice, frost, glacier, lava, beam, volumetric fire, lightning, light band, trail, shell, web);
  - 5 ground decal types (scorch, ripple, crack, shockwave, foam);
  - 3 feedback types (light-pool pulse, burst sphere, camera shake plus flash).

  A parameter block averages 176 fields. The author's arithmetic gives about 240 distinct skills by changing numbers alone, and about 2 400 by also varying aim and ground decals. They dismiss the next step, swapping material families, because many results would be recolours. The limit is no longer the engine but whether an effect is worth remembering.

## Techniques worth copying

- **Inject into PBR rather than writing new lighting.** The ice material hooks into `MeshStandardMaterial` through `onBeforeCompile`, fed by twenty-plus uniforms.
  - Cracks are computed in **world space**, so they keep one physical scale on a small shard and a tall pillar alike.
  - Veins are computed in **local space**, so they follow each crystal's own axis.
  - The rim glow is compressed with `glow /= 1.0 + glow * 0.22`. Otherwise the grazing-angle terms add up and the crystal blows out to white under bloom.
- **Instances store dice, not sizes.** Each ice shard stores only fractions and dimensionless jitter, plus the timestamp when it bursts. Metres, radians and seconds are read from the parameter table every frame. Dragging a slider therefore reshapes objects already on screen, even while paused. That is what makes the editor WYSIWYG without rebuilding anything.
- **One timeline, two aim shapes.** Every cast goes idle → travel → impact → fade → end, with a front advancing in m/s. The ice lance's front moves at 26 m/s over a 15 m range. Line and area aiming both reduce to one call: origin, direction, distance.
- **Budgets by area, not by length.** The ice lance's ground frost gets 3000 m² per cast, at most 96 patches, each no larger than 7 m. Over budget, the patch count is cut, not the patch size, because shrunken patches leave bare edges. Crystals use three InstancedMesh geometries, 190 instances by default with a hard cap of 288.
- **Reuse phases instead of adding states.** The nova beam charges by holding its front in the hand until it is full. Its travel, impact and fade phases then act as charge, fire and burn.
- **One formula on GPU and CPU.** In the rain-of-light skill, the falling pillars live in the vertex shader while impacts are triggered on the CPU. Both sides evaluate the same closed form: period = beam count × interval. Changing the interval reschedules pillars already in the air, and sparks never drift out of sync. The random functions on both sides must match exactly. No more than six landings are processed per frame.
- **Hull must contain the fire.** The meteor's volumetric-fire trail needs a real mesh around it for collision and culling. The JS radius profile and the shader's fire curve must agree.
- **Small render-pipeline details:**
  - Each frame makes six passes: packed depth, distortion, main scene, refraction, bloom, tone mapping. The first two run at half resolution.
  - Cascaded shadows are updated manually once per frame, not automatically on every pass.
  - Particles, lights, decals, fissures and burst spheres are shared systems, requested by name.
  - A fixed light pool lights whichever effects are nearest the camera.
  - Emission uses a fractional accumulator, so particle counts don't change with frame rate.

## Getting effects into the game

Publishing a skill sets six combat values: damage multiplier, cooldown, mana cost, max range, min distance and hit radius. The skill is then bound to Q, E, R, V or Z. What gets stored is a validated, replayable snapshot. `toPortedComposition` clamps timings to 30 s, drops disabled layers and keeps only the four legal phases.

Three patches, under two hundred lines in total, were each essential:

- **Logarithmic depth.** The game renderer uses log depth, and the reference projects' ShaderMaterials don't. Without the patch, effects are silently clipped by the terrain.
- **Ground height.** The shared systems work in absolute coordinates, and the designer assumed flat ground. Decals and fissures take their height from `options.height`, not `position.y`. Patching the wrong one leaves them floating above slopes.
- **Renderer state.** ultra-elements runs off-screen GPU simulation. Unless the render target, clear colour and `autoClear` are restored, the whole game screen goes blank. The first successful run's screenshots were all black.

The showcase clips were not screen recordings. The author stopped the frame loop, fixed the clock at 1/60 s, called render manually and read the canvas back. Each clip ends exactly when the ability manager reports no active instances.

## See Also

- [three.js game skills](../ai-game-creation/threejs-game-skills.md)
- [Cocos Engine](cocos-engine.md)
- [Starglade](../game-design-cases/starglade.md): another large Three.js game (MOBA, 200 Pilots)
- [Alderford game skills](../ai-game-creation/mengto-alderford-game-skills.md): Muse Video 2 spell studies rebuilt in three.js
- [Game vs graphics vs rendering engines](game-graphics-rendering-engines-landscape.md): Three.js as a graphics engine, not a game engine
- [Eteru-ThreeJS-VFX](eteru-threejs-vfx.md): browser studio of 4,930 deterministic spell presets with engine export and MCP
