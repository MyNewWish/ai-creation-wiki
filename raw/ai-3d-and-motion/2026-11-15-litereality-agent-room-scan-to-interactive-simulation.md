# 剑桥大学real2sim论文LiteReality-Agent 如何把房间扫描变成可交互的仿真场景

> Source: https://mp.weixin.qq.com/s/D8uqjp62-V-CewxNEeQ5xg (WeChat article by embodied智能的最后一块拼图)
> Collected: 2026-12-14
> Published: 2026-11-15

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English. Read the original at the source link above.

## Summary

- Chinese summary of Cambridge paper LiteReality-Agent (Zhening Huang et al., arXiv:2610.01863v1).
- Reconstruction as programming: from an RGB-D scan, repair layout, generate per-object assets, then a coding agent edits an executable `Room.py` against real photos, same-view renders and geometry. Walls, furniture, moving parts and colliders export to MuJoCo; the room stays editable code.
- 10 scenes: best mean on all four visual metrics, depth MAE 10.50 cm, 0 intersecting furniture-mesh pairs. Real-dynamics agreement not yet verified.
- Predecessor LiteReality used CAD retrieval in a fixed pipeline; shapes limited by the library, placement errors hard to fix with rules.

## Method

- Layout: input from LiteReality Scan (RGB, LiDAR depth + confidence, intrinsics/poses, point cloud, RoomPlan walls/openings/labelled boxes). Scene graph: nodes = surfaces, openings, objects; edges = support, wall attachment, opening ownership, functional grouping (chair grouped with desk, supported by floor, so box overlap is allowed). Wall snapping, corner alignment, local separation, small rescaling first; leftovers to an agent viewing the images. Caps: cumulative move 0.60 m horizontal / 0.08 m vertical; per-axis resize 15% (desks, chairs, sofas, beds), 35% otherwise.
- Objects: image model makes a clean reference. Procedural route for structured/articulated objects (e.g. sink cabinet with doors): Articraft-style `object.py` with part geometry, joint axes, pivots, limits, convex colliders; screened by short drop, single-joint release and tilted-gravity slide tests. Image-to-3D route for complex static objects (e.g. sofas): TRELLIS.2, checked for bad proportions, loose fragments, stuck background planes.
- Observe-edit-verify: evidence at room, wall or object scale; scene rebuilt from code and rendered with the photo's intrinsics and pose, separating misplacement from camera error. Walls stitched into metric images; agent reads edges off a metre grid; protruding objects still need original views. Order: wall materials, fixtures and lighting, small objects, procedural assets. New objects record `rests_on` / `attached_to`; each edit triggers checks. Round and tool-call budgets; last 10% of calls can be reserved for finishing and saving.
- Checks: after assembly, real-mesh intersection; convex approximations give move direction/distance; written back to `Room.py` and rebuilt. Support check: fail if gap > 1 cm or penetration > 2 cm; review if support covers under half the footprint.
- MuJoCo: walls/fixtures fixed, movable objects free joints, doors/drawers hinge or slide joints. Mass = effective class density × bounding-box volume, split over parts by volume. Export report lists fallback estimates.

## Evaluation

10 self-captured scenes, 620 views (offices, meeting rooms, kitchens, bedrooms). Baselines: LiteReality; GPT-6 Astra via Codex and Fable 5.1 via Claude Code, each RGB-only and +Scan. Renders 960×720 from recorded cameras under one uncalibrated lighting setup, so colour metrics depend on it.

| Method | SSIM | PSNR (dB) | RMSE | LPIPS | Depth MAE (cm) | Base near-contact | Intersecting pairs |
|---|---|---|---|---|---|---|---|
| LiteReality | 0.5609 | 11.881 | 0.2635 | 0.6709 | 15.03 | 85/85 (100%) | 43 |
| Fable 5.1 (RGB-only) | 0.5307 | 10.681 | 0.3008 | 0.7197 | 58.64 | 71/102 (69.6%) | 36 |
| Fable 5.1 (+Scan) | 0.5649 | 12.287 | 0.2506 | 0.6422 | 16.32 | 78/97 (80.4%) | 54 |
| GPT-6 (RGB-only) | 0.5742 | 11.549 | 0.2694 | 0.6910 | 40.51 | 65/94 (69.1%) | 14 |
| GPT-6 (+Scan) | 0.6004 | 12.967 | 0.2323 | 0.6250 | 13.33 | 58/92 (63.0%) | 24 |
| LiteReality-Agent | 0.6105 | 14.129 | 0.2033 | 0.5392 | 10.50 | 86/86 (100%) | 0 |

- vs GPT-6 (+Scan): PSNR +1.162 dB, LPIPS -13.7%, depth MAE -21.2%. Furniture counts differ by method.
- Scan input: depth MAE -67.1% (GPT-6), -72.2% (Fable 5.1); intersections 14 → 24, 36 → 54.
- Humans: 13 valid raters, 5 scenes each; 5-point scores 4.60 / 4.58 / 4.54 (layout / object / overall) vs GPT-6 (+Scan) 3.11 / 2.98 / 3.00; overall pairings 53 won, 11 tied, 1 lost. Descriptive only (uneven coverage, repeat raters).
- Layout repair: 107 boxes, 29 moved, 4 resized, issues 30 → 0, all by deterministic search; image-guided repair's benefit unverified.
- Demos: recolour rug, remove desk and chairs, add pendant lamp; kitchen in MuJoCo under pushes; Franka pick-and-place.

## Limits and future work

No per-module ablations; robot task success and sim-vs-real motion unquantified; real mass, friction, joint damping unmeasured; RoomPlan size/pose errors can survive passing checks. Future: larger scenes, held-out views, navigation and manipulation metrics.
