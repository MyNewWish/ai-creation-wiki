# 一张图变 3D 代码：这个开源项目狂揽 21K Star

> Source: https://mp.weixin.qq.com/s/E52gJL8Fyia0y1ugxXpwVA (WeChat article by AI提效赋能)
> Collected: 2026-12-14
> Published: 2026-11-17

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English. Read the original at the source link above.

## Facts

- img2threejs: photo of an object in, interactive Three.js model out; framed as image-to-code, not image-to-3D. 21.4k stars, 1.8k forks.
- Critique of alternatives: photogrammetry/mesh gives big binary .glb/.obj (no diff, no versioning); NeRF/3DGS can't be interacted with, taken apart or animated.
- Output: a TypeScript factory function any Three.js project imports; assets reviewable, diffable, revertible, composable. Only this procedural path is described.
- Eight passes: blockout, structural, form, material, surface, lighting, interaction, optimization. Each is rendered in a real browser and scored by AI vision against the original; failures are fixed before the next pass.
- Gates: image suitability (input), spec depth (blocks shallow plans), screenshot feedback (vision score at least 0.7).
- Scripts do mechanical work at zero tokens (image validation, spec check, comparison stitching, pipeline state); AI tokens go to analysis, spec, code, visual review.
- img2threejs-showcase: browser gallery; rotate, take apart, animate, view source. Demos: Man Robot (65 joints, arrows walk, shift runs, nine fighting moves); walkable 3D room; Tropical Island (27 parts); Doraemon House (isometric street diorama); Skybound Adventure (pixel platformer, PixiJS 2D).
- Uses: Three.js front-end, game prototypes from concept art, teaching/digital twins from equipment photos.

## Install

```
git clone https://github.com/img2threejs/img2threejs.git ~/.claude/skills/img2threejs
/img2threejs Rebuild this object as a Three.js model, keep the proportions, angles, and colours.
```

Result: a `.ts` file to import.
