# TRELLIS.2 (Microsoft): image-to-3D with PBR materials and training code

> Sources: Microsoft, TRELLIS.2 GitHub README, collected 2026-12-21; 极客精研社 (WeChat), 微软最新开源：3 秒生成 PBR 3D 模型，连训练代码都放出来了, 2026-11-26
> Raw: [trellis-2-readme](../../raw/ai-3d-and-motion/trellis-2-readme.md); [2026-11-26-trellis-2-3-second-pbr-3d-with-training-code](../../raw/ai-3d-and-motion/2026-11-26-trellis-2-3-second-pbr-3d-with-training-code.md)
> Updated: 2026-12-27

## Overview

TRELLIS.2 is Microsoft's MIT-licensed, 4B-parameter image-to-3D model. You give it one image and get back a fully textured, PBR-ready GLB with base colour, roughness, metallic and opacity, usable in Blender, Unity and Unreal. Microsoft has also released shape-conditioned texture generation for untextured models, and the full training code.

Other tools in this wiki already call it: [LiteReality-Agent](litereality-agent.md) uses it for assets, and [AssetFurnace](assetfurnace.md) lists it as a model.

The WeChat article presents it as new, but the repo's latest commit at collection dates from June. The article mainly walks through the release as it already stood.

## What's different

- **O-Voxel instead of iso-surfaces.** Many image-to-3D models represent shape as an implicit field (such as SDF) and then extract a surface. That approach breaks on thin, open or nested parts: cloth hems, leaves, hair, hollow machine interiors.
  - TRELLIS.2 uses a "field-free" sparse voxel structure, O-Voxel.
  - It keeps open surfaces, non-manifold geometry and internal enclosed structures without lossy conversion.
- **Compact latents.** A sparse 3D VAE with 16× spatial downsampling feeds a plain DiT.
- **Fast conversion:**
  - textured mesh → O-Voxel in under 10 s on a single CPU;
  - O-Voxel → textured mesh in under 100 ms on CUDA;
  - neither direction needs rendering or optimisation.
- **Real material channels.** Metal reflects scene lighting and glass can be transparent, instead of highlights being baked into the colour map.

## Speed (NVIDIA H100)

| Resolution | Total | Shape + material |
|---|---|---|
| 512³ | ~3 s | 2 s + 1 s |
| 1024³ | ~17 s | 10 s + 7 s |
| 1536³ | ~60 s | 35 s + 25 s |

The article suggests 512³ for exploring ideas and greyboxing a game scene, and the higher resolutions for final assets. Its "3 seconds" headline holds only on an H100.

## Running it

- **Requirements:**
  - Linux only (tested), so Windows users need WSL or a community port;
  - an NVIDIA GPU with at least 24 GB, verified on A100 and H100;
  - per the article, a 3090 or 4090 may work.
- **Setup:** Conda, Python 3.8+, PyTorch 2.6.0 with CUDA 12.4. Then run `setup.sh` with flags for flash-attn, nvdiffrast, nvdiffrec and Microsoft's own CuMesh, O-Voxel and FlexGEMM packages.
  - With several CUDA versions installed, set `CUDA_HOME`.
  - On GPUs without flash-attn (e.g. V100), use xformers via `ATTN_BACKEND`.
  - Installs are slow. If one fails, install the flags one at a time.
- **Usage:** `example.py` and `app.py` (web demo) handle image-to-3D. `example_texturing.py` and `app_texturing.py` texture an existing model. The article recommends trying the Hugging Face demo before setting anything up.
- **Transparency gotcha:** GLBs export in `OPAQUE` mode. The alpha channel is in the texture but switched off, so connect it to the material's opacity yourself in Blender.

## Training and fine-tuning

`train.py`, the configs and `data_toolkit` cover the whole stack:
- shape and texture SC-VAEs;
- staged sparse-structure, shape and texture flow models;
- 512 and 1024 fine-tuning;
- an Objaverse-XL data pipeline.

The article's point for small game teams: you can fine-tune on your own asset library to get a generator that keeps your house style, which matters more than saving on API fees.

## Caveats

- **Mixed licences.** The model and code are MIT, but the rendering pipeline uses NVIDIA's nvdiffrast and nvdiffrec under their own licences. Check those before shipping a commercial product built on the full pipeline.
- **High hardware bar.** 24 GB VRAM and Linux put local use out of reach for many users.

## See Also

- [LiteReality-Agent](litereality-agent.md): uses TRELLIS.2 assets in its real-to-sim pipeline
- [AssetFurnace](assetfurnace.md): a local studio for rigged, animated GLBs
- [img2threejs](img2threejs.md): image to procedural Three.js, an alternative to generated meshes
- [Code Any Shape](code-any-shape.md): image to editable Blender code
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [CurseForge creator rewards](../game-design-cases/curseforge-creator-rewards.md): a channel that pays for small game assets
- [Image → 3D model: quick pick](image-to-3d-model-quick-pick.md): TripoSR vs TRELLIS vs Hunyuan3D-2 by speed, quality, VRAM and licence
- [MeshFlow](meshflow.md): turns a dense mesh into artist-like topology in ~1 s (non-commercial licence)
