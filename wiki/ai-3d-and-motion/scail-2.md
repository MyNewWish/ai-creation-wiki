# SCAIL-2

> Sources: zai-org, SCAIL-2 GitHub README and repository metadata, collected 2026-12-10
> Raw: [scail-2-readme](../../raw/ai-3d-and-motion/scail-2-readme.md)
> Updated: 2026-12-10

## Overview

SCAIL-2 (zai-org/SCAIL-2, Apache-2.0) is the official implementation of "SCAIL-2: Unifying Controlled Character Animation with End-to-end In-Context Conditioning". It is an open model that animates a reference character from a driving video, or replaces a character in a video. As of collection: 1353 stars; created 2026-05-28. It succeeds SCAIL (zai-org/SCAIL), which the source calls SCAIL-1/SCAIL-Preview.

## Key ideas

- **No intermediate pose.** SCAIL-1 relied on skeleton maps, which are ambiguous in complex scenes and limit driving sources to human motion (not animals, for example). SCAIL-2 drives the animation end to end instead, trained with data built from off-the-shelf models including SCAIL-Preview and Wan-Animate.
- **Bias-Aware DPO.** Improves details. The DPO LoRA is released.
- **Masks are critical inputs.**
  - Black and white mark background visibility.
  - Colours map character regions to the driving motion.
  - Masks also enable zero-shot multi-reference generation, for back views and close-ups.
- **Modes:** animation (end-to-end or pose-driven) and replacement.

## Timeline

- **2026.06.09:** model and inference code open-sourced, plus ComfyUI integration.
- **2026.07.15:** a Relighting LoRA.
- **2026.08.06:** training code released.

The weights are on Hugging Face and ModelScope, with the Wan VAE and T5 bundled in.

## See Also

- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Openfield](../ai-video-creation/openfield.md), whose person swap is a similar job on MiniMax H3
