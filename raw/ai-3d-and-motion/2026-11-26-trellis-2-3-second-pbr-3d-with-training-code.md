# 微软最新开源：3 秒生成 PBR 3D 模型，连训练代码都放出来了

> Source: https://mp.weixin.qq.com/s/iXoNOLhXApEEMjANDqSwbg (WeChat article by 极客精研社)
> Collected: 2026-12-21
> Published: 2026-11-26

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts the wiki cites, paraphrased in English, with names and numbers verbatim.

## Facts

- Microsoft's TRELLIS.2 (repo microsoft/TRELLIS.2): image in, model with full PBR textures out, importable into Blender and Unity.
- Writer's framing: many AI 3D tools give fused topology (cloth stuck to legs) and baked fake highlights that break under new lighting.
- Approach: instead of implicit fields such as SDF plus iso-surface extraction (which fails on thin, hollow or nested parts — cloth hems, leaves, hair, hollow machine interiors), a field-free sparse voxel structure O-Voxel, a sparse 3D VAE with 16 倍 spatial downsampling, and a standard DiT; 40 亿 parameters.
- Keeps open surfaces, non-manifold geometry and internal enclosed structures. Conversion: textured mesh → O-Voxel under 10 秒 on a single CPU core; O-Voxel → textured mesh under 100 毫秒 on CUDA; no rendering or iterative optimisation.
- PBR channels base colour, roughness, metallic and opacity generated together; .glb works in Unreal, Unity, Blender.
- app_texturing.py and example_texturing.py: generate PBR textures for an existing untextured model.
- Pitfall: .glb exported in OPAQUE mode by default; alpha is in the texture but inactive — connect it to the material's opacity manually in Blender.
- Speeds measured on an NVIDIA H100: 512³ about 3 秒 (2 + 1), 1024³ about 17 秒 (10 + 7), 1536³ about 60 秒 (35 + 25). Suggested use: 512³ for ideas and greybox scenes, higher for finals.
- Local requirements: tested only on Linux (Windows users need WSL or community ports); NVIDIA GPU with at least 24GB, verified on A100 and H100 — a 3090 or 4090 may be tried. Python 3.8+, Conda, PyTorch 2.6.0, CUDA 12.4; set CUDA_HOME with several CUDA versions; flash-attn by default, xformers via ATTN_BACKEND on cards like V100; three in-house packages to compile: O-Voxel, FlexGEMM (Triton sparse convolution), CuMesh (CUDA remeshing, decimation, UV unwrapping). Install can be slow; install setup.sh flags one by one on errors. Try the Hugging Face online demo first.
- Training code released: train.py, configs, data_toolkit; shape SC-VAE and texture SC-VAE, staged sparse-structure, shape and texture flow models, 512 and 1024 fine-tuning configs, following an Objaverse-XL pipeline. Point for small studios: fine-tune on your own asset library for a consistent house style.
- Licence: model and main code MIT; the rendering and PBR split-sum pipeline uses NVIDIA nvdiffrast and nvdiffrec under their own licences — check before commercial packaging.
