# LiteReality-Agent (Cambridge)

> Sources: embodied智能的最后一块拼图 (WeChat), "剑桥大学real2sim论文LiteReality-Agent 如何把房间扫描变成可交互的仿真场景", 2026-11-15, summarising Zhening Huang et al., arXiv:2610.01863v1
> Raw: [2026-11-15-litereality-agent-room-scan-to-interactive-simulation](../../raw/ai-3d-and-motion/2026-11-15-litereality-agent-room-scan-to-interactive-simulation.md)
> Updated: 2026-12-26

## Overview

LiteReality-Agent is a real-to-sim research system from Cambridge. It treats indoor 3D reconstruction as a programming task. The input is an RGB-D room scan. The system repairs the room layout, generates a separate asset for each object, and then has a coding agent repeatedly edit an executable `Room.py`, checking against real photos, renders from the same viewpoints, and geometric measurements. Walls, furniture, moving parts and collision bodies export to MuJoCo, and the rebuilt room stays editable as code.

On 10 indoor scenes it had the best mean on all four visual metrics. Depth mean absolute error was 10.50 cm, and 0 pairs of furniture meshes intersected. The authors say this supports visual and geometric quality, but agreement with real-world dynamics is still unmeasured. This page is based on a Chinese summary of the paper (arXiv:2610.01863v1), not the paper itself.

It improves on the earlier LiteReality, which assembled rooms from retrieved CAD models through a fixed pipeline. Retrieved shapes were limited by the model library, and placement errors were hard to fix with preset rules.

## Pipeline

1. **Repair the layout first.**
   - *Input:* the LiteReality Scan capture: RGB, LiDAR depth with confidence, camera intrinsics and poses, a derived point cloud, and RoomPlan walls, openings and labelled object boxes.
   - *Scene graph:* nodes are surfaces, openings and objects. Edges record support, wall attachment, which wall an opening belongs to, and functional grouping. Because a chair and a desk can be grouped, and the chair's support is the floor, the chair's box may overlap the desk without being flagged as an error.
   - *Repair order:* snapping to walls, aligning corners, local separation and small rescaling come first. Problems left over go to an agent that can see the original images.
   - *Limits:* cumulative moves are capped at 0.60 m horizontally and 0.08 m vertically. Per-axis resizing is capped at 15% for desks, chairs, sofas and beds, and 35% for other classes.
2. **Generate each object by its structure.** An image model makes a clean reference picture of each object. Then:
   - **Procedural:** objects with clear structure or moving parts, such as a sink cabinet with doors, get an `object.py` in the Articraft style. It defines part geometry, joint axes, pivots and limits, with convex collision bodies. Short drop, single-joint-release and tilted-gravity slide tests screen for simulation problems.
   - **Image-to-3D:** visually complex, mostly static objects, such as sofas, go through TRELLIS.2. The meshes are checked for wrong proportions, loose fragments and stuck background planes.
3. **Observe → edit → verify.**
   - *Evidence:* the agent can gather it at three scales: the whole room, one wall, or one object. Before each comparison the scene is rebuilt from code and rendered with the photo's own intrinsics and pose. Fixing the camera this way separates a misplaced object from a camera error.
   - *Wall stitching:* walls are stitched into metric images, so the agent can read an object's edges off a metre grid and write its size and position into `Room.py`. Protruding objects distort in this projection, so they still need the original views.
   - *Refinement order:* wall materials, then fixtures and lighting, then small objects, then the procedural assets.
   - *Relations and checks:* new objects record `rests_on` or `attached_to`, and every edit triggers quality checks.
   - *Budgets:* rounds and tool calls are capped, and the last 10% of calls can be reserved for finishing edits and saving.
4. **Collision and support checks.**
   - *Collisions:* after assembly, the real meshes are checked for intersections. Convex approximations estimate which way and how far to move an object, the fix is written back to `Room.py`, and the scene is rebuilt.
   - *Support:* a separate check catches floating furniture. It fails on a gap over 1 cm or a penetration over 2 cm. It flags for review when the support surface covers less than half the object's footprint.
   - *MuJoCo export:* walls and fixtures are fixed, movable objects get free joints, and doors and drawers get hinge or slide joints. Mass is estimated as effective class density × bounding-box volume, split over parts by volume. The export report lists every fallback estimate.

## Evaluation

The data was 10 self-captured indoor scenes with 620 camera views: offices, meeting rooms, kitchens and bedrooms. Baselines were LiteReality, plus GPT-6 Astra run through Codex and Fable 5.1 run through Claude Code. Each general agent was tested with photos only (RGB-only) and with the full scan (+Scan). Renders were 960×720 from recorded cameras, under the same uncalibrated lighting setup, so colour metrics depend on that setting too.

| Method | SSIM | PSNR (dB) | RMSE | LPIPS | Depth MAE (cm) | Furniture base near-contact | Intersecting pairs |
|---|---|---|---|---|---|---|---|
| LiteReality | 0.5609 | 11.881 | 0.2635 | 0.6709 | 15.03 | 85/85 (100%) | 43 |
| Fable 5.1 (RGB-only) | 0.5307 | 10.681 | 0.3008 | 0.7197 | 58.64 | 71/102 (69.6%) | 36 |
| Fable 5.1 (+Scan) | 0.5649 | 12.287 | 0.2506 | 0.6422 | 16.32 | 78/97 (80.4%) | 54 |
| GPT-6 (RGB-only) | 0.5742 | 11.549 | 0.2694 | 0.6910 | 40.51 | 65/94 (69.1%) | 14 |
| GPT-6 (+Scan) | 0.6004 | 12.967 | 0.2323 | 0.6250 | 13.33 | 58/92 (63.0%) | 24 |
| LiteReality-Agent | 0.6105 | 14.129 | 0.2033 | 0.5392 | 10.50 | 86/86 (100%) | 0 |

- **Against the best general agent, GPT-6 (+Scan):** PSNR is 1.162 dB higher, LPIPS is 13.7% lower and depth MAE is 21.2% lower. Methods detected different numbers of furniture items, which the table's denominators show.
- **Scan data helps general agents, but they collide more.** With the scan, GPT-6 and Fable 5.1 cut depth MAE by 67.1% and 72.2%. But intersecting pairs rose from 14 to 24 and from 36 to 54.
- **Human ratings.** 13 valid raters each covered 5 scenes. On a 5-point scale, LiteReality-Agent scored 4.60, 4.58 and 4.54 for layout accuracy, object similarity and overall similarity. GPT-6 (+Scan) scored 3.11, 2.98 and 3.00. In 65 overall-similarity pairings LiteReality-Agent won 53, tied 11 and lost 1. The summary calls these descriptive, because scene coverage was uneven and raters contributed several scores each.
- **Layout repair.** Of 107 input boxes, 29 moved and 4 were resized, and layout-checker issues fell from 30 to 0. Deterministic search solved all of them, so the image-guided repair step showed no extra measured benefit.
- **Demos:** recolouring a rug, removing a desk and chairs, adding a pendant lamp; a kitchen in MuJoCo responding to pushes; and a Franka arm doing pick-and-place.

## Limits stated in the summary

- There are no per-module ablations, so the results support only the system as a whole.
- Robot task success rates and how well simulated motion matches real motion are not quantified.
- Real masses, friction and joint damping are not measured.
- Initial errors in RoomPlan sizes and poses can survive even when geometric checks pass.
- The authors plan future work on larger scenes, held-out views, and navigation and manipulation task metrics.

## See Also

- [3D Model Anything (Wes Bos)](3d-model-anything.md): open-source iPhone LiDAR + RoomPlan capture with an agent rebuilding a Three.js room by comparing renders with the original photos
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Sculta](sculta.md)
- [TRELLIS.2 (Microsoft)](trellis-2.md): MIT 4B image-to-3D model with PBR materials and full training code
- [blender-anything](blender-anything.md): phone video → measured, editable Blender room with an evidence list
- [OOOSplat](ooosplat.md): local one-click video/photos → Gaussian splats (COLMAP + Brush), with an MCP server for agents
- [LEGO-Anything (UMD + AWS)](lego-anything.md): single photo → Codex writes a Blender scene program; benchmark plus a check-and-rollback plugin
