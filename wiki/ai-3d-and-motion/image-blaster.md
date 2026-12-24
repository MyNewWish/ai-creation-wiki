# image-blaster

> Sources: neilsonnn, image-blaster GitHub README and repository metadata, collected 2026-12-10
> Raw: [image-blaster-readme](../../raw/ai-3d-and-motion/image-blaster-readme.md)
> Updated: 2026-12-24

## Overview

image-blaster (neilsonnn/image-blaster, MIT) is "An image-to-world skillset for Claude": a Claude Code project that turns **one image into a 3D environment**. As of collection: 13075 stars; created 2026-04-21. The README claims it gets from an image to a fully meshed 3D environment in under 5 minutes.

## What it makes

From the input image it creates:
1. `.glb` / `.obj` models of all *dynamic* objects
2. a Gaussian splat (`.spz`) of the *static* environment
3. ambient looping sound and object-specific physics SFX (`.mp3`)

## Models used

| Model | Job | Via |
|---|---|---|
| World Labs `marble-1.1` | environment | World Labs |
| `nano-banana` (alternative: `gpt-image-2`) | image cleanup and object references | — |
| `hunyuan-3d` | meshes | FAL |
| `elevenlabs-sfx` | sound | — |

You need World Labs and FAL API keys. The output can be embedded in Unity, Unreal, Godot, Blender or Three.js.

## See Also

- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [ArtCraft](../ai-video-creation/artcraft.md), which also uses World Labs Marble
- [Photo → 3D parallax Live Photo](photo-to-3d-parallax-live-photo.md): local matting + FLUX fill + Depth Anything 3, rendered in OpenGL or 3DGS
- [OOOSplat](ooosplat.md): local one-click video/photos → Gaussian splats (COLMAP + Brush), with an MCP server for agents
