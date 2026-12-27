# Image → 3D model: a quick pick between TripoSR, TRELLIS and Hunyuan3D-2

> Sources: 六叔记事 (WeChat), "不用学 Blender：3 个项目把「图变 3D」拆", 2026-11-21
> Raw: [2026-11-21-image-to-3d-triposr-trellis-hunyuan3d](../../raw/ai-3d-and-motion/2026-11-21-image-to-3d-triposr-trellis-hunyuan3d.md)
> Updated: 2026-12-27

## Overview

A short WeChat roundup on the first hard step in 3D work: turning **one product or character image into a usable model**. It sorts three open projects by job: **TripoSR** when you need speed, **TRELLIS** when you need mesh quality, and **Hunyuan3D-2** when you want shape and texture in one pipeline.

The figures below are the post's own and were not checked against the projects' READMEs. The newer [TRELLIS.2](trellis-2.md) has its own page in this wiki, based on its README.

## The three, side by side

| | TripoSR | TRELLIS (Microsoft) | Hunyuan3D-2 (Tencent) |
|---|---|---|---|
| Best for | instant rough models for preview | high-quality meshes for games and e-commerce display | shape, then texture, in one run |
| Input | image | image or text | image |
| Speed and output | under 0.5 seconds on an A100; weak back side and detail | GLB with 1024 textures | DiT makes an untextured "white model", then Paint adds texture |
| VRAM | 6GB | 16GB minimum, and environment setup often stalls | 6GB for shape, 16GB with texture |
| Licence | MIT | MIT | **Tencent community licence**: check the terms before commercial use |

**Shared limits:**
- All three need an **NVIDIA GPU**. Open source saves the software cost, not the GPU cost.
- The AI does the manual labour of modeling, but it doesn't know what the object *should* look like. That judgement is still yours.

## How to start

The post's advice: get **one** tool working on a clean product photo with a white background, then use the others to improve quality. In practice:
1. **TripoSR** to check the silhouette.
2. **TRELLIS** (or TRELLIS.2) for the final mesh.
3. **Hunyuan3D-2** when you also want generated textures.

## Related in this wiki

- **[TRELLIS.2](trellis-2.md):** Microsoft's newer image-to-3D model with PBR materials and training code.
- **[AssetFurnace](assetfurnace.md):** a local studio that puts Pixal3D, TRELLIS.2 and Hunyuan3D behind one interface, with licence records per file, and then rigs and animates the result.
- **[img2threejs](img2threejs.md):** the agent route, writing a procedural Three.js model or calling a paid service instead of running a local model.
- **[OOOSplat](ooosplat.md):** for real objects you can film, it captures them as a Gaussian splat instead of guessing from one image.

## See Also

- [TRELLIS.2](trellis-2.md)
- [AssetFurnace](assetfurnace.md)
- [img2threejs](img2threejs.md)
- [OOOSplat](ooosplat.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [MeshFlow](meshflow.md): post-step from dense AI mesh to artist-like topology (non-commercial)
