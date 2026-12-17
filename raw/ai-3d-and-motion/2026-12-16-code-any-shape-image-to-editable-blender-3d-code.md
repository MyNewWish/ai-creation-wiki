# 给一张图直接生成 Blender 可编辑 3D 代码：免费开源 Code Any Shape，告别改不动的死网格

> Source: https://mp.weixin.qq.com/s/3VC0_quQHT2pepD6vK1I8A (WeChat article by 晚风逐云开)
> Collected: 2026-12-17
> Published: 2026-12-16

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English (names, commands and numbers verbatim), plus a few short quotes. Read the original at the source link above.

## What it is

- Code Any Shape: open-sourced jointly by Johns Hopkins University, UIUC, Stanford and other teams. Given one image, it outputs parametric 3D code that runs in Blender, instead of a "dead mesh" (死网格) of triangles that is hard to edit.
- Core: a 4B-parameter vision-language model fine-tuned from Qwen3.5-4B. Code and weights are Apache-2.0, free for commercial use.
- Repo: https://github.com/dyfcalid/code-any-shape . A Hugging Face online demo exists (link given in the article's pinned comment, not in the body).
- Open-sourced in December 2026 (2026 年 12 月刚开源); early, actively iterating.

## Editable output

- A gear image yields a Python-style script with named constants, e.g. line 5 `TEETH = 24`. Change 24 to 36 or 48 and rerun: pitch, outer diameter and structure regenerate geometrically.
- Skateboard example: `cas generate examples/images/skateboard.png` produces a 21-line `outputs/skateboard.py` starting with `LENGTH = 1.02`, `WIDTH = .372`, `RADIUS = .054`, `DECK_RIBS = 3`. Changing `RADIUS = .054` to `RADIUS = .08` and running `cas run outputs/skateboard.py` rebuilds `skateboard.glb` in Blender in 0.6 秒 (0.6 s).
- Also accepts GLB, OBJ, STL, PLY and FBX meshes: it renders them as grey-model images from training views, then infers editable code (reverse-engineering an existing mesh).

## GeoFunc language

- Writing raw Blender Python (bpy) with LLMs: long, messy API; the article says a model writing 100 lines often hits 3 syntax errors and agents loop generate → render → inspect → fix, costing several dollars and minutes per object.
- GeoFunc: a functional geometry language embedded in Python, published on PyPI (`pip install geofunc`). 11 大类, 86 个纯函数词 (11 categories, 86 pure-function words) under the `gf` namespace. No imports; each program defines one `geometry()` function; lengths are plain numbers, angles in radians; one canonical form per instruction; deterministic results in Blender.
- Training data: CAS-600K, 60 万 (600K) image–3D–code triples. Inference is a single feedforward pass, no render-and-retry loop.

## Benchmarks (official, CAS-Bench)

- CAS-Bench: 2,000 test objects across five classes: mechanical parts, architecture, furniture/home, vehicles, organic forms.
- Generation success rate: Code Any Shape 4B 80.7%; three top closed-source models writing Blender Python in one shot: 47.5%, 44.3% and 36.0%.
- Accuracy vs cost across 20 test entries: F@0.02 of 80.5 at $0.0027 per inference — said to match flagship coding agents in accuracy at about 1/200 of their cost.

## Requirements and caveats

1. Bound to Blender 5.0.1: GeoFunc scripts only run in Blender 5.0.1; other versions produce different meshes. Setup:
   ```
   git clone https://github.com/dyfcalid/code-any-shape.git
   cd code-any-shape
   pip install -e .
   export GEOFUNC_BLENDER=/path/to/blender-5.0.1-linux-x64/blender
   geofunc doctor
   ```
2. Local model: Linux + Python 3.11+ + NVIDIA GPU with 16GB VRAM. Not for Windows ultrabooks or 8GB cards.
3. Trained on clean-background, single canonical-view, grey-model renders; cluttered real photos degrade results. Workarounds: rembg to remove background then MoGe-2 normals to a grey render; or SAM 3D Objects to reconstruct a coarse mesh, then `cas generate`. The Hugging Face demo has this preprocessing built in.

## Which route

- Try free: the Hugging Face demo — no 4B weights, Linux or Blender 5.0.1 needed.
- Batch assets: Linux + 16GB+ GPU, `pip install -e ".[vllm]"`, `cas generate --backend vllm`, several times faster than single-image inference.
- Commercial: main code and weights Apache-2.0, but the optional `geofunc-extra-objects` (helix / lathe-curve features, derived from an old Blender add-on) is GPL-2.0-or-later; isolate it when shipping.
