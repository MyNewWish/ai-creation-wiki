# MotionBricks (NVIDIA)

> Sources: NVlabs, motionbricks GitHub README and repository metadata, collected 2026-12-10
> Raw: [motionbricks-readme](../../raw/ai-3d-and-motion/motionbricks-readme.md)
> Updated: 2026-12-10

## Overview

MotionBricks (NVlabs/motionbricks) is the official implementation of the SIGGRAPH 2026 paper "MotionBricks: Scalable Real-Time Motions with Modular Latent Generative Model and Smart Primitives". It is a modular latent generative model that **animates characters and robots in real time**. As of collection: 1873 stars; created 2026-04-21. The first release was a Unitree G1 preview inside GR00T Whole-Body Control.

## How it works

- **Inputs and outputs.** Each generation fills the motion at 30 Hz between:
  - a **context** of the four most recent poses
  - a **target** of one to four poses to reach
- **Duration.** The model picks it: 6 to 16 tokens, about 0.6 to 1.9 s.
- **Three learned modules:**
  - a root module for duration and path
  - a masked-token transformer pose module
  - a VQ-VAE decoder
- **Longer motion.** Generations are chained, using the last four played poses as the next context.
- **Models.** Pretrained models for the SOMA body and Unitree G1 ship as ONNX. One runtime drives both.
- **Runtime stack.** Warp, Newton and TensorRT, so an NVIDIA GPU is required. Tested on an RTX 4090 on Windows and Linux.
- **Demos and editors:**
  - an Inbetweener
  - a Scene Preview where a character walks, vaults, ducks and sits through a scene
  - editors for Smart Primitives and scenes

## Licences

| Part | Licence |
|---|---|
| Code | Apache 2.0 |
| Docs and media | CC BY 4.0 |
| Models | NVIDIA Open Model Agreement |
| Sample motions | NVIDIA Sample Data Evaluation License |

## See Also

- [Kimodo](kimodo.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
