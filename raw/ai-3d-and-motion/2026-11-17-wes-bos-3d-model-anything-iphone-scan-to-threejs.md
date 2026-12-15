# 把整个房间扫进浏览器：Wes Bos 开源 3D Model Anything，iPhone+AI 重建可编辑三维场景

> Source: https://mp.weixin.qq.com/s/2pxmBVwI_sGbOrhxxfogKQ (WeChat article by Any技术)
> Collected: 2026-12-14
> Published: 2026-11-17

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English, plus 1 short quote. Read the original at the source link above.

## Facts

- By Wes Bos (JavaScript educator, JavaScript30). Scan a room with a LiDAR iPhone; a coding agent rebuilds it as an editable, walkable Three.js scene. Parts: iPhone capture app, Three.js viewer, agent skill `scan-to-threejs`; ships a rebuild of Wes's office. Iterative workflow, not one-click; indoor rooms for now.
- Capture (LiDAR, iOS 17+), one AR session: RoomPlan walls/doors/windows/openings/furniture boxes; LiDAR mesh saved as PLY, triangles green where photos cover, red where not; auto posed photos with pose and intrinsics; depth 256×192 with confidence up to 5 fps plus 640×480 colour. Per-house room library, resumable scans, version comparison, zip export via AirDrop; each finished room saved at once (crash loses only current room); export format reserves house-level assembly.
- Rebuild: agent reads the format guide, checks measurements and photos, builds the scene, renders from the photos' camera poses, compares and fixes until it matches.
- Viewer: dollhouse, first-person walk, top-down, wireframe, knolling.
- Photo textures within a 48MP budget keep detail between LiDAR vertices. Delivered as SKILL.md + reference docs + Python helpers. Output is plain Three.js, static-hostable.
- At article time: 2,621 stars, 391 forks, mainly Swift, created 2026-10-21; article says "上线仅 12 天". Code and skill MIT; demo images/textures under ASSETS-LICENSE; third-party trademarks not covered. Privacy reminder for home scans.

## Usage

- Demo: https://wesbos.github.io/3d-model-anything/
- Viewer: Node.js 22.12+, `npm ci`, `npm run dev`, http://localhost:5188. Demo lacks raw scan, so Scan and Overlay modes are off; they work for your rooms.
- App: build `apps/house-capture` in Xcode (not on App Store). Non-LiDAR devices can import/view only.
- Unzip to `data/captures-in/<room>/`, then: "Use scan-to-threejs to rebuild the room in data/captures-in/my-room, inspect the measurements and photos, create an editable scene, and compare rendered views with the original photographs."
- Helpers: Python 3, Pillow (photo comparison), optional NumPy + Open3D (depth), `agent-browser` CLI. New rooms in `demos/`, registered in `demos/index.ts`.
- Repo: https://github.com/wesbos/3d-model-anything
