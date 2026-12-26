# LEGO-Anything (UMD + AWS): coding agents rebuild a 3D scene in Blender from one photo, and a plugin that stops them breaking it

> Sources: AALink (WeChat), "LEGO-Anything：面向三维场景重建的编程智能体", 2026-12-19, summarising Xirui Li et al., arXiv:2609.36380v1
> Raw: [2026-12-19-lego-anything-coding-agents-3d-scene-reconstruction](../../raw/ai-3d-and-motion/2026-12-19-lego-anything-coding-agents-3d-scene-reconstruction.md)
> Updated: 2026-12-26

## Overview

**LEGO-Anything** is a research framework from the University of Maryland and AWS. A **general-purpose coding agent** (Codex) gets **one RGB photo** and writes a **Blender Python scene program** that spells out the objects, their geometry, their placement and the camera. The program drives Blender 5.0.1 through **Blender MCP** (see [MCP for Blender](mcp-for-blender.md)) and saves an editable `scene.blend`, a `scene.glb` and a render.

The agent works in a loop: plan, write a chunk of code, run it, render, compare with the photo, inspect the scene graph, then decide which code to change. Because the result is code plus a real scene rather than a mesh blob, every object stays **separate, editable and queryable**.

The paper contributes three things:
- **LEGO-Bench,** a benchmark;
- **LEGO-Plugin,** a training-free harness plugin;
- **LEGO-World,** a test of the built scene as a visual representation.

No code repository is named in the source; there's a project page only.

## LEGO-Bench: what agents can and can't do yet

- **The benchmark.** 104 indoor and outdoor scenes built in the LychSim simulator from professional Fab asset packs (licensed for AI use), rendered to 208 photo-like images with exact geometry, depth and masks kept as ground truth.
- **Scoring:**
  - **Validity:** does the file reopen?
  - **Geometry:** per-object F1 on visible surfaces, using the agent's own camera.
  - **Appearance:** a pixel match after re-rendering.
- **Results.** Agents now **deliver valid files almost every time** (all six exceed 97%), but **geometry is far from solved**. The best model scores 52.4% geometry indoors and 34.0% outdoors. The procedural baseline VIGA also delivers 100% valid files but scores only 10.8% on geometry. A dedicated reconstruction method, Gen3DSR, scores higher on geometry but produces no appearance result.
- **What makes it harder.** Scores fall as objects are added and are worse outdoors. **Reasoning effort matters a lot** for the strongest models: on office tasks the top model goes from 32.3% to 61.8% between Codex Low and XHigh, at a much higher token cost.
- **Moving parts are unsolved.** Recovering doors and drawers (articulated parts) scored zero in a pilot test.

## Why agents stall: they break their own good work

Tracing intermediate versions showed two failure modes:
- **Late first scene.** A weaker model took about a fifth of its run to produce the first checkable scene, against a tenth for the strongest.
- **Damaging later edits.** For one model, 29.6% of edits lowered the score, and the final version ended 3.2 points below its best intermediate. In one bedroom even the best model fell from 33.90% to 4.35% when a later step darkened the scene.

**Models can't reliably judge geometry from renders.** Asked to pick the better of two versions, they chose correctly only about 45% of the time for geometry, and about 62% for appearance. Judging their own work gave no advantage.

## LEGO-Plugin: checks, transactions, rollback

A training-free plugin added to the agent harness as **MCP tools, procedures and runtime checks**:
1. **Enhanced initialization.** VGGT estimates the camera and room frame up front, and each visible object gets a normalized centre, extent, relative depth and front-to-back order.
2. **Grounded refinement.** SAM 3 masks and Depth Anything V2 relative depth let the agent measure whether an object's projected centre, size and depth order match the photo. It also checks support, collisions and orientation. Every check returns **pass, fail or unknown**, with the measured deviation.
3. **Version control as transactions.** Before an edit, the agent declares which objects it may change, which are **protected** and what counts as success. The plugin snapshots the scene, **rejects edits that touch protected objects** (or the camera), and **rolls back** on failure. The harness won't let the agent finish while checks are stale or renders unchecked.

On 42 office tasks, all six models improved. **Weaker models gained most** (+55% to +63% relative, about 7 to 8 points), while the strongest gained 2.1%.

## LEGO-World: the scene as an answer key

From the frozen reconstructed scene you can read off detection boxes, instance masks and relative depth for the original photo, with no extra training. Accuracy is about half of a dedicated detector (box AP 30.14 against DINO's 59.88), much lower for pixel-accurate masks, and roughly double the depth error. The scene is useful as a structured representation, but its accuracy is limited by reconstruction quality.

## For creators

- **A recipe for any agent Blender loop.** Get an **early checkable scene**, **measure against the reference** instead of eyeballing renders, **scope each edit and protect what's done**, and **roll back on regressions**. These apply to [Blender skills](blender-skills.md), [blender-anything](blender-anything.md) and [Codex + Blender MCP](codex-blender-mcp-ghost-ship.md) workflows. They're also the same discipline as the folder scopes and acceptance commands in the [12-role AI wuxia studio](../ai-game-creation/twelve-role-ai-wuxia-studio.md).
- **Treat a valid file with caution.** A file that opens is not a correct scene. Check object placement along the view direction, not just whether the silhouette matches.

## See Also

- [LiteReality-Agent (Cambridge)](litereality-agent.md)
- [blender-anything](blender-anything.md)
- [MCP for Blender](mcp-for-blender.md)
- [3D Model Anything (Wes Bos)](3d-model-anything.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
