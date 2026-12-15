# 一句话给角色绑骨骼、生成动作，北大开源Agentic 3D动画框架！

> Source: https://mp.weixin.qq.com/s/0dX8xDegWRCG66Y0Iz5UzA (WeChat account 智猩猩AI)
> Collected: 2026-12-11
> Published: 2026-12-05

> **Note:** The full article is copyrighted by its publisher and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English. Read the original at the source link above.

## About the piece

Compiled by 智猩猩AI from a submission by the Peking University OpenDCAI team. It presents the paper *3AGameFactory-Motion: Agentic Rigging and Reliable Complex Motion Generation for Diverse 3D Assets* (PKU with Nanyang Technological University, CAS Institute of Automation, Tencent Hunyuan and others).

- Paper: huggingface.co/papers/2611.30013
- Code: github.com/OpenDCAI/GameFactory-3A

## The wider 3AGameFactory project

Splits a game request into production tasks (3D assets, character motion, audio, CG video), then assembles them with gameplay and UI into an engine project, delivering a runnable, playable, verifiable game slice. Supports UE5, Unity, Blender and three.js. The motion framework from the paper is implemented in this repo.

## Three routes to 3D character animation

1. Dedicated motion model trained on motion data.
2. Video model generates the motion, which is recovered in 3D and mapped onto the skeleton.
3. An LLM writes a motion program (which parts move, when, along which trajectory).

Combo example: within 2.2 s, left punch, right punch, turning back-kick. The dedicated model mostly stayed in guard and crouch and missed the back-kick; the video route had the kick but missed both punches.

Numeric accuracy (same reference skeleton, Claude involved, out of 100): dedicated model 7.36, video recovery 11.00, LLM direct generation 47.03.

## DivDynBench

850 motion tasks over 50 3D assets in six body types: humanoid, multi-legged, axial (bending along the main body axis), winged, mixed-limb, mechanical. 428 descriptive tasks (judged on matching the instruction's meaning and completing every phase in order) and 422 numeric tasks (explicit duration, angle, distance or count; judged on deviation from the target).

## Framework

- Per-frame joint coordinates from an LLM are costly and don't preserve bone lengths or contacts, so the framework rigs first, then generates motion.
- The agent splits the instruction into phases with timing, picks key parts and end-effectors, and plans their per-phase trajectories and targets.
- An executor solves full-body pose with kinematics, then fixes interpenetration and ground contact against the deformed mesh; the exported animation is verified.
- The agent writes only a few intent parameters, which the article says lowers cost and improves rigging reliability and motion control.
- Full-body route and local motion are written separately, so edits are local (e.g. delay a centaur's forehoof landing by changing that phase's timing, then re-solve).

### Rigging from a bare mesh

Skeleton Gen + Skinning = Rigging: render 2D projections from several views, draw 2D skeletons per view, fit the 3D skeleton to them, use the projections again for skinning. Examples: a nine-tailed fox's tails occlude each other from the front, so the top view separates them into individual bone chains; a door gets a pivot along its hinge so the panel turns as one piece.

Rigging was evaluated separately on 49 assets: averaged by category, both base models reached 100% source-mesh fidelity once plugged into the framework (the rig stays on the user's mesh); joint placement and surface partitioning also improved.

## Examples by body type

- Multi-legged: scorpion circles a target and stabs toward the centre twice; Claude alone got the half-circle route but kept the tail curled up; with the framework the tail strikes down en route.
- Humanoid: the 2.2 s combo — guard, two punches, turn, back-kick, recovery.
- Mechanical: kicked door swings to its limit, rebounds with decreasing amplitude, settles near fully open.
- Axial: dragon spirals up around a vertical axis, three turns in the first 4.5 s, then raises its head (whole-body trajectory plus a local target in the next phase).
- Winged: flaps forward, punches, flips and strikes down in the air, then hovers with wings spread.
- Mixed-limb: centaur rears on hind hooves, forehooves paw in turn, arms raised; lands forehooves in order and stands steady.

## Why it matters (authors' pitch, paraphrased)

Motion-dependent game ideas often need to be playable before you know if they're fun; rigging and animation are an up-front cost for solo developers and small teams. Making the first animation cheaper lets more ideas reach a playable version.
