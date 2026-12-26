# Codex + Blender MCP: a poster turned into a 7-second ghost-ship animation

> Sources: 水爷怪谈C4D (WeChat), "为什么大多数人用Codex调Blender做出来的3维效果很丑！我靠这4步做出游戏级CG！！", 2026-12-21
> Raw: [2026-12-21-codex-blender-mcp-ghost-ship-animation](../../raw/ai-3d-and-motion/2026-12-21-codex-blender-mcp-ghost-ship-animation.md)
> Updated: 2026-12-26

## Overview

A designer (formerly at Tencent ISUX, now at ByteDance, per the post) turned their own 《DOTA 2》 fan poster into a **7-second 3D animation**. Rather than asking GPT for an image, they had **Codex drive Blender on their computer through Blender MCP**. The poster shows a pirate captain with a sword, a sunset, and a ghost ship.

The thesis is in the title: most Codex-plus-Blender results look bad because people accept the first render. The real question is whether the AI hands you **an image or an editable project**. This one ended as a poster, an animation and a project of about 56 MB that can still be re-cut.

## The four corrections

### 1. Textures fool the front view, not a camera orbit

The first pass placed the captain, sword and sun correctly. But much of the ship's detail was **pixels lifted from the poster and pasted on**. Pasted detail breaks when the camera turns and cannot move with a filling sail or running water.

- The instruction: because the final output is an animation, it must use real models.
- After the rebuild, the agent turned materials off and shot a **360° turntable** to check hull width and sail spacing before relighting.

### 2. The ship is water, not wood

The rebuilt ship looked too much like a wooden ship, while in the art the bow is a curling wave.

- Only the deck under the captain stays wood. **Ship and sea share one seawater material**: deep teal where the hull is thick, sunset showing through where the sail edges are thin, and water running off the hull back into the sea.
- To hide a bright seam under the hull when a wave drops, the lower edges of **11 water curtains** follow the wave surface.

### 3. If the ship is there from frame one, the swing means nothing

A 5-second draft showed the whole ship from the start. It was re-staged so the sword summons the ship:

- **Captain:** the camera pushes in, he lowers his weight, turns and raises the blade. It pauses high, then sweeps (the sword-tip arc was drawn as a guide line).
- **Sea:** near water swells first and the crest rolls into the bow. The sides pull out next, and the masts and sails unfold last. You are still watching a wave when you suddenly recognise a ship.

### 4. Verify with numbers, not just eyes

A script sampled **1,423 lower-edge points per frame across 168 frames (239,064 samples)** and confirmed every one sat below the wave surface, so no seam shows. The untextured model and the render were overlaid to check the water shapes and the light through the sails. In the final cut the ship is hidden at the start, and the poster composition lands only at **frame 139**.

## The prompt, in short

The post publishes its prompt. Paraphrased:

- Build strictly from the reference image.
- **No texture or textured-card shortcuts** for main elements; model them.
- The ship is gathered water, so its material must match the sea.
- Use instances to save resources, but never as an excuse to cut corners.
- Use my modelling skill to refine the scene and character models.
- Make 7 seconds in which no ship is visible until the swing. Then waves rise, the crest becomes the bow, and the sides and sails unfold in order. Water flows down the hull, and the emergence is shot again from the side.

## Takeaways

- **Ask for geometry whenever anything will move or the camera will turn.** Telling the agent to model instead of texture is the single instruction that changed the result most.
- **Review like a 3D artist.** Check untextured turntables, same-camera overlays and frame-by-frame scripted checks. The author says the slow part of 3D was never rendering but orbiting, finding errors and fixing motion, and the agent did that loop.
- **The human still judges what to redo.** All three story fixes (water not wood, summon not reveal, hide the seam) came from the designer. In the author's words, judging when to redo something is still our own job.

## See Also

- [Blender Skills](blender-skills.md): a skill pack that drives Blender over MCP
- [Astra 3D Studio and a 20-tool stack](astra-3d-studio-and-20-tool-stack.md)
- [Alderford game skills](../ai-game-creation/mengto-alderford-game-skills.md): the same evidence-driven visual QA loop, in three.js
- [Bob](bob.md): an agent 3D engine that replaces Blender scripting
- [Cocos Creator + MCP, stage first](../ai-game-creation/cocos-creator-mcp-stage-first.md): editable scenes over runtime-generated games
- [blender-anything](blender-anything.md): phone video → measured, editable Blender room with an evidence list
- [3d-builder](3d-builder.md): seven Codex skills for running a Blender/UE5 production (checkpoints, self-review, render delivery)
- [MCP for Blender](mcp-for-blender.md): the community agent-to-Blender bridge (formerly blender-mcp, GPL-3.0 from v2.4.0) with visual self-checks
