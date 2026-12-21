# 3AGameFactory-Motion (OpenDCAI)

> Sources: 智猩猩AI (contributed by the PKU OpenDCAI team), 2026-12-05; 游侠精灵 (WeChat), 一句话给角色绑骨骼、生成动作，北大开源Agentic 3D动画框架！, 2026-12-08
> Raw: [2026-12-05-3agamefactory-motion-agentic-rigging-and-motion](../../raw/ai-3d-and-motion/2026-12-05-3agamefactory-motion-agentic-rigging-and-motion.md); [2026-12-08-3agamefactory-motion-rigging-and-motion-for-games](../../raw/ai-3d-and-motion/2026-12-08-3agamefactory-motion-rigging-and-motion-for-games.md)
> Updated: 2026-12-21

## Overview

3AGameFactory-Motion is an agentic framework that rigs a 3D asset and generates controlled motion for it from one natural-language instruction. It comes from a paper, *3AGameFactory-Motion: Agentic Rigging and Reliable Complex Motion Generation for Diverse 3D Assets*. Peking University wrote it together with Nanyang Technological University, the CAS Institute of Automation, Tencent Hunyuan and others. The paper compares three ways of generating 3D animation and concludes that an LLM writing a motion program works best. It also introduces a benchmark, DivDynBench. The framework is implemented in the open-source 3AGameFactory repository.

- Paper: huggingface.co/papers/2611.30013 (also arxiv.org/html/2611.30013v1)
- Code: github.com/OpenDCAI/GameFactory-3A

## The wider 3AGameFactory project

3AGameFactory splits a game request into production tasks: 3D assets, character motion, audio and CG video. It then assembles these, together with gameplay and UI, into an engine project. The goal is a game slice you can run, play and verify. It supports UE5, Unity, Blender and three.js.

## Three ways to animate a 3D character

1. **A dedicated motion model** trained on motion data.
2. **Video first:** a video model generates the motion, which is then recovered in 3D and mapped onto the skeleton.
3. **An LLM writes a motion program:** it states which parts move, when, and along which trajectory.

Routes 1 and 2 tend to drop parts of complex instructions. The paper's example is a combo: within 2.2 seconds, left punch, right punch, then a turning back-kick.
- The dedicated model mostly stayed in a guard pose and a crouch, and never did the back-kick.
- The video-recovered animation had the kick but missed both punches.

Numeric accuracy was compared with the same reference skeleton and Claude in the loop, on a 100-point scale:

| Route | Numeric accuracy |
|---|---|
| Dedicated motion model | 7.36 |
| Video recovery | 11.00 |
| LLM generates directly | 47.03 |
| LLM + the motion framework | 50.72 |

These scores come from 422 numeric-constraint tasks. A second article (游侠精灵) names the baselines and adds two numbers:
- **Motion-model route:** GPT-6.1 Sol planned the phases and MoMask generated the motion.
- **Video route:** Seedance 2.5 made the motion video, and DuoMo recovered it.
- **With the framework:** 50.72, against Claude alone at 47.03.
- **Humanoid-only comparison:** MotionBricks, with trajectory guidance, scored 49.09, so dedicated models still have their strengths.

The figures come from specific model pairings on a reference skeleton, not from general rankings.

## DivDynBench

- **Size:** 850 motion tasks on 50 3D assets.
- **Six body types:** humanoid, multi-legged, axial (bends along the main body axis), winged, mixed-limb and mechanical.
- **Two task types:**
  - 428 descriptive tasks, scored on whether the motion matches the instruction's meaning and completes every phase in order.
  - 422 numeric tasks, which give explicit duration, angle, distance or count. They are scored on how far the actual time, angle or displacement is from the target.

## How the framework works

The LLM alone is not enough. Having it output every joint's coordinates frame by frame is costly, and it does not keep bone lengths or contacts right. So the framework rigs first, then generates motion:

1. **Plan.** The agent splits the instruction into phases and sets their timing. It picks key body parts and end-effectors, and plans their trajectory and targets for each phase.
2. **Solve.** An executor uses kinematics to get the full-body pose. It then fixes interpenetration and ground contact against the deformed mesh.
3. **Verify** the exported animation.

The agent writes only a few parameters that express intent. According to the article, this lowers generation cost and makes rigging and motion control more reliable. Because full-body route and local motion are separate in the program, edits are easy: to make a centaur's forehooves land later, change that phase's timing and let the executor re-solve.

### Rigging from a bare mesh

If the input is only a mesh, the framework rigs it first: **Skeleton Gen + Skinning = Rigging**.
1. It renders 2D projections of the object from several views and draws a 2D skeleton in each view.
2. It fits the 3D skeleton to those 2D skeletons.
3. It uses the projections again for skinning.

Two examples:
- A nine-tailed fox's tails occlude each other from the front. The top view separates them, so each tail gets its own bone chain.
- A door gets a pivot along its hinge, so the panel turns as one piece.

Rigging was evaluated separately on 49 assets. Averaged by category, both base models reached 100% source-mesh fidelity once plugged into the framework, which means the rig stays on the mesh the user supplied. Joint placement and surface partitioning also improved.

## Examples by body type

- **Multi-legged:** a scorpion circles a target and stabs toward the centre twice on the way. Claude alone got the half-circle route but kept the tail curled up. With the framework, the tail strikes down on the way.
- **Humanoid:** the 2.2-second combo. It runs guard, two punches, a turn, a back-kick, then recovery.
- **Mechanical:** a kicked door swings to its limit and rebounds a few times. Each rebound is smaller, and it settles near fully open.
- **Axial:** a dragon spirals up around a vertical axis, finishing three turns in the first 4.5 seconds, then raises its head. The spiral is a whole-body trajectory, and the head lift is a local target in the next phase.
- **Winged:** a character flaps forward, punches, flips and strikes down in the air, then hovers with wings spread.
- **Mixed-limb:** a centaur rears. Its hind hooves hold its weight while the forehooves paw in turn and the arms lift. It then lands forehooves in order and stands steady.

## Why it matters for games

The second article frames the choice of route practically:
- **Dedicated motion models** suit standard humanoid actions such as starts, waves and dodges.
- **Video** is the quickest way to explore a performance's rhythm, but check that the extracted animation contains every move.
- **Explicit phases, joints and timing** suit odd-shaped bosses, mechanical props and combos that must hit on a beat.

Its example is a scorpion boss whose second tail stab comes too early. You change that phase's timing, let the executor re-solve, then realign hit detection, sound and effects. This is the article's illustration, not an experiment from the paper.

Its acceptance checklist for exported GLBs:
- no foot sliding;
- a readable wind-up;
- a clean return to idle;
- collision and damage triggers that keep up with the motion.


A game idea that depends on character motion often has to be playable before you know whether it is fun. Rigging and animating before that point is a real up-front cost for solo developers and small teams. The authors pitch the framework as a way to cut that cost, so more ideas reach a playable first version.

## See Also

- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Kimodo (NVIDIA)](kimodo.md), a dedicated motion diffusion model (the first route above)
- [AssetFurnace](assetfurnace.md), another sentence-to-rigged-animated-character pipeline
- [OpenGame](../ai-game-creation/opengame.md), which bundles GameFactory-3A runtime kits
