# Photo → 3D parallax Live Photo: matting + inpainting + depth, rendered in OpenGL or 3DGS

> Sources: 蓝发少年Linky (WeChat), "做个工具，给照片转创意3D live效果！", 2026-12-07
> Raw: [2026-12-07-photo-to-3d-parallax-live-photo](../../raw/ai-3d-and-motion/2026-12-07-photo-to-3d-parallax-live-photo.md)
> Updated: 2026-12-24

## Overview

A creator's write-up of a small personal tool, in the spirit of Apple Photos' spatial photos. It turns **one still photo into a short 3D camera-move video or Live Photo** by separating the person from the background and moving a virtual camera, so near and far layers shift at different speeds (parallax).

No code is published. The page is here as a **recipe**: it is built entirely from open models, it runs locally, and it never redraws the subject's face.

## The pipeline

```mermaid
flowchart LR
    P[Photo] --> M["Cut out person<br/>BiRefNet-portrait"]
    P --> F["Fill the hole + extend edges<br/>FLUX"]
    M --> D1["Depth of original<br/>Depth Anything 3"]
    F --> D2["Depth of clean background<br/>Depth Anything 3"]
    D1 --> R{Render}
    D2 --> R
    R --> GL["OpenGL: sample layers per frame<br/>12 preset moves"]
    R --> GS["3DGS: pixels → Gaussians, gsplat<br/>2 preset moves"]
    GL --> V[Video, original resolution, 60 fps → Live Photo]
    GS --> V
```

1. **Matting** with BiRefNet-portrait. It keeps semi-transparent hair wisps better than Photoshop's auto-select, though very long, fine strands still drop out.
2. **Fill and outpaint** with FLUX. Fill the hole where the person stood, so it doesn't show when the camera moves, and extend the edges so the frame never reveals black borders.
3. **Depth, computed twice** with Depth Anything 3: once on the original, once on the clean background. The two layers then move by different amounts.
4. **Render.**
   - **OpenGL** composites the foreground and background layers from their depth maps for each camera position. It has 12 preset moves with springy entrance animations.
   - **3DGS** lifts pixels into Gaussians and draws them with gsplat. It has only 2 presets, because it is less developed.

**Extras:** because subject and background are separate, two more PNG layers can slide in between and in front, for magazine-cover or graffiti looks. Export to the phone and convert to a Live Photo there.

## Why not just image-to-video?

The author's comparison:

| | This layered-parallax recipe | Image-to-video models |
|---|---|---|
| Face | untouched (no redrawing) | can drift or change |
| Speed and cost | local; after the one-time matting, fill and depth pass, a new move takes about ten seconds | slow and costs credits |
| Resolution | original resolution, 60 fps, 4K Live Photos | limited by the model |
| Motion | camera moves and layer animation only | real subject motion |

**Limits:** results depend heavily on the photo. Pose, and whether the subject touches the foreground or background, decide which move works, and some outputs come out glitchy. The idea isn't new either; a friend pointed to similar papers from 2020.

**Next step the author suggests:** go fully Gaussian, export the point cloud, and key camera paths by hand in a 3D tool.

## Related

- **[image-blaster](image-blaster.md)** and **[img2threejs](img2threejs.md):** the heavier version of the same move, turning one image into a navigable 3D scene rather than a parallax clip.
- **[LangCore Live2D Studio](langcore-live2d-studio.md):** the 2.5D layered idea applied to characters, with AI-split layers deformed by a rig.
- **[blender-anything](blender-anything.md):** real geometry measured from video, the opposite end from a single-photo depth guess.

## See Also

- [image-blaster](image-blaster.md)
- [img2threejs](img2threejs.md)
- [LangCore Live2D Studio](langcore-live2d-studio.md)
- [blender-anything](blender-anything.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Rigby2D](rigby2d.md): open-source 2D skeletal animation editor (Spine alternative) with AutoRig and an optional MCP server
- [OOOSplat](ooosplat.md): local one-click video/photos → Gaussian splats (COLMAP + Brush), with an MCP server for agents
