# 3D Model Anything (Wes Bos)

> Sources: Any技术 (WeChat), "把整个房间扫进浏览器：Wes Bos 开源 3D Model Anything，iPhone+AI 重建可编辑三维场景", 2026-11-17
> Raw: [2026-11-17-wes-bos-3d-model-anything-iphone-scan-to-threejs](../../raw/ai-3d-and-motion/2026-11-17-wes-bos-3d-model-anything-iphone-scan-to-threejs.md)
> Updated: 2026-12-26

## Overview

3D Model Anything (wesbos/3d-model-anything) is by Wes Bos, the JavaScript educator behind JavaScript30. You scan a real room with a LiDAR iPhone, and a coding agent rebuilds it as an editable Three.js scene you can walk through in the browser. The repo has three parts: an iPhone capture app, a Three.js viewer and an agent skill called `scan-to-threejs`. It also ships a rebuild of Wes's own office as a live demo. The source article stresses that this is not a one-click scanner. It is an iterative workflow: the app records evidence, and the agent measures, models and corrects against the photos. It targets indoor rooms for now. Facts here come from one Chinese tech-account article, not from the README.

## Pipeline

1. **Capture (iPhone app).** Needs a device with LiDAR on iOS 17+. One AR session records four kinds of evidence:
   - RoomPlan structure: walls, doors, windows, openings and furniture bounding boxes.
   - A LiDAR mesh saved as PLY, shown live with triangles that turn green where photos cover them and red where they don't.
   - Posed photos taken automatically where they add the most coverage, each with exact camera pose and intrinsics.
   - Depth frames: 256×192 depth with confidence at up to 5 frames per second, plus 640×480 colour.

   Rooms build up over days in a per-house room library, with resumable scans and version comparison. Each finished room is saved to disk at once, so a crash loses only the current room. A room exports as a zip, which can be shared over AirDrop. The export format already leaves room for assembling a whole house.
2. **Rebuild (agent).** Unzip the capture into `data/captures-in/<room>/`. Then ask a coding agent that supports local skills, such as Claude Code, to use `scan-to-threejs` on it. The agent reads the format guide, checks measurements and photos, and builds the scene step by step. It then renders views from the same camera poses as the original photos, compares them, and fixes what differs until they match.
3. **View (browser).** The built-in viewer offers five views: dollhouse, first-person walk, top-down, wireframe and a "knolling" view that lays the objects out side by side.

## Design points the article highlights

- **Evidence first, not a black box.** The agent measures, then models, then checks against photos, rather than generating from nothing.
- **Same-pose visual comparison** is the closed loop: because every photo carries its pose, the agent can see where its render differs.
- **Texture budget.** Photo textures are allocated within a 48MP budget, so photo detail survives between LiDAR vertices.
- **Delivered as a standard agent skill** (SKILL.md, reference docs, Python helper scripts), so any agent with local-skill support can use it.
- **Output is plain Three.js**, with no proprietary viewer, so it can go on static hosting.

## Running it

- **Demo:** the office rebuild is online at https://wesbos.github.io/3d-model-anything/.
- **Viewer:** Node.js 22.12+, then `npm ci` and `npm run dev`; it serves on http://localhost:5188. The demo ships the rebuilt office and curated textures but not the raw scan, so Scan and Overlay modes are disabled for it. Both work for your own rooms.
- **App:** build `apps/house-capture` yourself in Xcode. It is not on the App Store. Devices without LiDAR can import and view scans but cannot scan.
- **Helpers:** Python 3; Pillow for photo comparison; optionally NumPy and Open3D for depth reconstruction; the `agent-browser` CLI for capture scripts. New rooms go in `demos/` and are registered in `demos/index.ts`.

## Repo and licence

At the time of the article the repo had 2,621 stars and 391 forks, mainly Swift, created on 2026-10-21. Code and skill are MIT. The office demo images and textures fall under a separate ASSETS-LICENSE, and third-party trademarks and products seen in the scenes are not covered by the code licence. The article reminds readers that scanning your own home raises privacy concerns.

The article says the repo was "上线仅 12 天" (online only 12 days). That does not match its own creation date of 2026-10-21 and the 2026-11-17 publish date, which are 27 days apart. The text was probably written earlier than it was published.

## See Also

- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [img2threejs](img2threejs.md)
- [LiteReality-Agent (Cambridge)](litereality-agent.md): research system with the same scan → agent-edited scene code → same-pose photo comparison loop, exporting to MuJoCo
- [image-blaster](image-blaster.md)
- [teardown](teardown.md)
- [blender-anything](blender-anything.md): phone video → measured, editable Blender room with an evidence list
- [LEGO-Anything (UMD + AWS)](lego-anything.md): the same render-and-compare loop in Blender, from a single photo, with a benchmark
