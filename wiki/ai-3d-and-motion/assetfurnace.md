# AssetFurnace (image-to-3dlab)

> Sources: Bingeljell, image-to-3dlab GitHub README and repository metadata, collected 2026-12-10
> Raw: [image-to-3dlab-readme](../../raw/ai-3d-and-motion/image-to-3dlab-readme.md)
> Updated: 2026-12-24

## Overview

AssetFurnace (repo Bingeljell/image-to-3dlab, Apache-2.0, Python) is a **local** image-to-3D studio that runs in the browser. It turns a sentence or a picture into a textured, rigged, animated game character on your own Apple Silicon Mac or NVIDIA PC (AMD via ROCm for some backends). As of collection: 1411 stars; created 2026-08-02. Nothing is uploaded and there are no credits; the README stresses Apple Silicon support.

## Features

- **Pipeline:** picture (FLUX.2) → 3D model → game clean-up → skeleton → animation, with moves from 21 presets, output as GLB.
- **3D backends** behind one studio:
  - Pixal3D, which the README calls its best
  - TRELLIS.2
  - Hunyuan3D

  Each states its size and licence and asks before downloading weights.
- **Licence records.** Every file carries a record of the licences behind it.
- **Export** for Roblox Studio and Unity bone names.
- **Add-ons and prop sheets,** which make many props from one image.

## Release cadence

Very fast: 0.4.0 (2026-10-08) added rigged characters, and 0.7.0 (2026-12-03) added building from four pictures.

## See Also

- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [img2threejs](img2threejs.md)
- [TRELLIS.2 (Microsoft)](trellis-2.md): MIT 4B image-to-3D model with PBR materials and full training code
- [Image → 3D model: quick pick](image-to-3d-model-quick-pick.md): TripoSR vs TRELLIS vs Hunyuan3D-2 by speed, quality, VRAM and licence
