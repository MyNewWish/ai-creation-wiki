# img2threejs

> Sources: img2threejs, img2threejs GitHub README and repository metadata, collected 2026-12-10; AI提效赋能 (WeChat), "一张图变 3D 代码：这个开源项目狂揽 21K Star", 2026-11-17
> Raw: [img2threejs-readme](../../raw/ai-3d-and-motion/img2threejs-readme.md); [2026-11-17-img2threejs-image-to-threejs-code-21k-star](../../raw/ai-3d-and-motion/2026-11-17-img2threejs-image-to-threejs-code-21k-star.md)
> Updated: 2026-12-24

## Overview

img2threejs (img2threejs/img2threejs, Apache-2.0, Python) rebuilds the object in a reference image as a 3D model. As of collection: 22971 stars; created 2026-07-15. It runs as an agent workflow under Hermes, Claude Code, Codex or OpenCode, and is agent-agnostic about vision and browser tools. It has two paths:

- **Procedural (the default without a generator).** Produces a TypeScript `THREE.Group` factory built from primitives, procedural shaders and generated geometry. It has a runtime hierarchy, so it is animation-ready, and contains no mesh files. The live gallery at img2threejs.io shows these models.
- **Textured.** An image-to-3D generator, via a paid Tripo MCP account, makes the mesh and PBR textures. Blender cleans and renders it, and the host model reviews likeness to the reference, producing a GLB.

## Assets as code

A Chinese tech account (AI提效赋能) frames img2threejs as "image-to-code" rather than image-to-3D. Its argument is that the two usual routes both fall short. Photogrammetry and mesh extraction give large binary .glb/.obj files that cannot be diffed or versioned. NeRF and 3D Gaussian Splatting look good but cannot be interacted with, taken apart or animated. img2threejs instead outputs a TypeScript factory function that any Three.js project can import, so a 3D asset can be reviewed, diffed, rolled back and composed like code. The article describes only this procedural path and does not mention the textured Tripo/GLB route from the README.

At the time of the article (2026-11-17) the account counted 21.4k stars and 1.8k forks. The README metadata collected on 2026-12-10 showed 22971 stars.

## Eight-pass pipeline

The README and the article list the same eight build passes: blockout → structural → form → material → surface → lighting → interaction → optimization. After each pass the code is rendered in a real browser and the screenshot is scored by AI vision against the reference. A pass that falls short is corrected before the next one starts. According to the article, three gates guard the passes:

- an image-suitability gate on the input;
- a spec-depth gate that blocks shallow modelling plans;
- a screenshot-feedback gate that requires a vision score ≥ 0.7.

**Token split.** Deterministic scripts do the mechanical work at no token cost: validating the image, checking spec completeness, stitching comparison images and tracking pipeline state. The AI spends tokens only on analysing the image, writing the spec, writing code and judging the visual review.

## Showcase and install (per the article)

The img2threejs-showcase repo runs a browser gallery where each case can be rotated, taken apart and animated, with its source one click away. The article names Man Robot (65 joints, arrow-key walking, shift to run, nine fighting moves), a walkable 3D room, Tropical Island (27 selectable parts), Doraemon House (an isometric street diorama) and Skybound Adventure, a playable pixel-art platformer that is a PixiJS 2D experiment.

To install it as a Claude Code skill, clone the repo into `~/.claude/skills/img2threejs` and call `/img2threejs` with a brief such as "Rebuild this object as a Three.js model, keep the proportions, angles, and colours." The result is a `.ts` file ready to import. Suggested uses: Three.js front-end work, game prototyping from concept art, and teaching or digital-twin models built from equipment photos.

## See Also

- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [3D Model Anything](3d-model-anything.md)
- [Three.js Game Skills](../ai-game-creation/threejs-game-skills.md)
- [Code Any Shape](code-any-shape.md), image to editable Blender code from a dedicated model
- [Papercraft](papercraft.md), a skill that builds pop-up paper worlds in three.js
- [TRELLIS.2 (Microsoft)](trellis-2.md): MIT 4B image-to-3D model with PBR materials and full training code
- [Alderford game skills](../ai-game-creation/mengto-alderford-game-skills.md): multipart rigging of Tripo3D characters
- [Photo → 3D parallax Live Photo](photo-to-3d-parallax-live-photo.md): local matting + FLUX fill + Depth Anything 3, rendered in OpenGL or 3DGS
- [Image → 3D model: quick pick](image-to-3d-model-quick-pick.md): TripoSR vs TRELLIS vs Hunyuan3D-2 by speed, quality, VRAM and licence
