# Sac小王子3D游戏教程：从AI资产到Unity可玩场景 / Sac's Little Prince: An AI 3D Game Production Guide

> Source: https://blog.mushroom.cv/blog/sac-little-prince-ai-game-workflow/ (Mushroom Research Blog, author: Mycelium Protocol; bilingual Chinese/English post)
> Collected: 2026-12-15
> Published: 2026-10-19

> **Note:** The article is by Mycelium Protocol, licensed CC BY 4.0. Per this repo's rule for blog articles, the full text is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English (numbers, names and commands verbatim), plus a few short quotes. Read the original at the source link above.

## What the post is

- A production guide built around Sac's (@Saccc_c) 3D game based on *The Little Prince*. It separates the creator's reported workflow from the blog's own engineering additions. Practice target: a small scene where the player can walk, pick up a watering can and water a flower.
- Explicitly not a reproduction: "We did not run the creator's project, generate models, rig characters, build Unity output or benchmark gameplay." The blog's actual checks were source tracing, official docs and HTTP inspection of the live page and build entries.

## Original sources located

- Launch post by Sac (@Saccc_c) links the game and an approximately 63-second demonstration video: https://x.com/Saccc_c/status/2109962425512734739
- Tutorial post: https://x.com/Saccc_c/status/2110694725640474759 → full X Article: https://x.com/i/article/2110601994578866176
- Playable site: https://littleprince.dev/ , page title 小王子：星辰之旅.
- Direct X access was restricted; the article data was retrieved through the public FxTwitter proxy, which records creation on October 15 and modification on October 17.
- The creator's article says complete code and more detailed material will be published on GitHub the following week — "a plan, not evidence of release". The blog checked eight public repositories under the candidate account Sac-Y plus exact searches and found no confirmed official repository as of its October 19, 2026 check.
- Creator claims, not verified by the blog: 16 development days (制作花了16天) and nearly three million aggregate views (累计接近300万浏览).
- The tutorial includes a Tripo promotional link; generation services and paid plugins are not free.

## Creator's reported tool split

- Planning/PRD: Fable 5.1. Visual references: Image 2.5. 3D assets: Tripo. Code and scene assembly: Opus 5.5. Iteration: Astra. The blog treats these as the creator's labels, not verified model IDs.
- Stage table (reported tool → deliverable):
  - Product planning — planning model → scene scope, actions, completion conditions, exclusions
  - Visual design — image model → consistent references plus layout and scale constraints
  - Distinctive props — Tripo H3.1 → importable meshes, materials, provenance
  - Character mesh — Smart Mesh P2.0 → editable geometry that can deform
  - Rig and motion — Blender, Auto-Rig Pro, Mixamo → bone mapping, skinning checks, exportable animation
  - Playable product — Unity and coding agents → controls, collisions, state, persistence, target build

## Blog's recommended steps (its additions)

1. **Vertical slice:** one courtyard; start near a chair, pick up the watering can, water a flower, get completion feedback. Prototype with cubes and a capsule first; validate the loop "before paying for detailed assets". Excludes interplanetary maps, chapters, combat, multiplayer.
   - Quote: "inspectable intermediate artifacts make the pipeline reusable" (Mycelium Protocol's conclusion: PRD, asset list, bone map, evidence folder travel with the project).
2. **References then asset split:** approve a main image, then overhead and oblique views, plus a layout sketch. Build terrain/paths/walls with primitives; generate distinctive trees, sculptures, flowers, props separately; avoid one fused courtyard mesh. H3.1 prioritizes detailed geometry (image/multiview input, PBR, topology options); Smart Mesh P2.0 emphasizes controllable, editable topology — "alternative routes, not mandatory consecutive stages".
3. **Asset contract:** stable IDs, keep references/raw/cleaned/engine-import versions. Example record `watering_can_01`: `target_height_m` 0.3, `max_triangles` 6000, `texture_edge_px` 1024, pivot `handle_grip`, collider `simple_proxy` (a starting budget, not measured). Uncompressed, no mipmaps: 1024×1024 RGBA ≈ 4 MiB; 2048×2048 ≈ 16 MiB. Folders: References, SourceAssets, Blender, Assets/Art, Assets/Prefabs, Assets/Scenes, Assets/Scripts, Evidence.
4. **Agent tool connections:** Blender's own CLI/Python (`blender --version`; `blender --background --python scripts/assemble_scene.py`), no third-party "Blender CLI" needed. Unity's official architecture: standalone Unity CLI, the Pipeline package in a running Editor, and the CLI's optional MCP mode. Unity deprecated the old MCP server embedded in `com.unity.ai.assistant`, but not `unity mcp`. Requires a Unity 6.0-or-later project. Commands: `unity auth login`, `unity pipeline install`, `unity pipeline list`, `unity command`; `--project-path` for multiple projects; `unity mcp configure claude` for MCP-only clients. Third-party MCP projects are separate implementations.
5. **Scene assembly in passes:** prefabs separate visual mesh, collider, interaction anchor, script. Three fixed review cameras (overhead layout, player view, interaction close-up); passes: position/scale → navigation/occlusion → lighting/materials. Reviewer-agent prompt: compare same-camera screenshots, fix only the top three issues per round. Screenshots cannot prove collision or state.
6. **Character:** creator uses a four-view T-pose reference and P2.0. Check the untextured mesh (shoulders, elbows, hips, knees, fingers) before binding. Auto-Rig Pro is a paid Blender add-on; test arm raises, elbow bends, squats, turns; bake motion for export.
7. **Retargeting:** minimum clips idle, walk, turn, pickup, carry, watering. Auto-Rig Pro Remap; Unity Humanoid Avatars — "Copy From Other Avatar" is not universal. Choose one movement authority (script vs root motion) to avoid double movement.
8. **Holding the can:** creator adapts a close Mixamo action with arm IK. Blog's interaction contract: approach → grip → lift/carry → water → release, one system drives the prop at a time.
9. **Target build:** the live site's four Build files (`.data.br`, `.framework.js.br`, `.wasm.br`, `.loader.js`) all returned 200 to HEAD requests; the homepage includes a WebGPU compatibility message. Gameplay, controls and frame rate were not tested. Brotli needs `Content-Encoding: br` for native delivery.

## Troubleshooting table (summary)

Huge/sideways character → units, axes, export preset. Sliding feet → clip speed, root motion, duplicate movement. Fine in Blender, distorted in Unity → export skeleton, baking, Avatar, weights. Floating can → coordinate spaces, parenting, competing physics/animation. Browser stuck loading → console, paths, compression/MIME, graphics support.
