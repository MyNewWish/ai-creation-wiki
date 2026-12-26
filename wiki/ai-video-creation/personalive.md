# PersonaLive (GVCLab): streaming portrait animation for live digital humans, and what it really does on a consumer GPU

> Sources: Ning说 (WeChat), "12GB 显存跑无限长人像动画，直播数字人天塌了", 2026-12-19; GVCLab/PersonaLive and okdalto/ComfyUI-PersonaLive repository metadata, collected 2026-12-26
> Raw: [2026-12-19-personalive-hands-on](../../raw/ai-video-creation/2026-12-19-personalive-hands-on.md); [2026-12-25-loxi-edit-realtime-character-replacement](../../raw/ai-video-creation/2026-12-25-loxi-edit-realtime-character-replacement.md)
> Updated: 2026-12-26

## Overview

**PersonaLive** (GVCLab, CVPR 2026, **Apache-2.0**, 4448 stars at collection) animates **one portrait photo** from a driving video or **your webcam** into an **infinite-length, streamable** talking-head video. Lip shape, expression and head pose follow the driver.

It comes with a browser WebUI (upload, Fuse, start), full three-stage training code and a **ComfyUI plugin** (okdalto/ComfyUI-PersonaLive). Full-body animation and editing were added in 2026-08.

## How it works

It's a Stable-Diffusion-based pipeline:
1. **Lock the identity.** A CLIP image encoder and a **reference UNet** capture the face.
2. **Read the motion.** A motion extractor, motion encoder and pose guider take keypoints and movement from the webcam.
3. **Generate.** A **3D denoising UNet** draws the frames, and a **temporal module** keeps them coherent.
4. **Decode.** The VAE turns latents into frames.

The local weights come to about **14.5 GB**, made up of SD image-variations parts and PersonaLive's own UNets.

## Requirements and a reality check

- **Setup.** Python 3.10 (Conda); Node.js 18+ for the WebUI; optional TensorRT, whose official example device is an **H100**. The project positions **12GB VRAM** as the tier for streaming long video.
- **Hands-on result.** On an RTX 3090 (24GB VRAM, 128GB RAM) with the Driving FPS set to 4, the portrait followed the tester's face **but was noticeably choppy**. The tester believes the smooth demos come from H100-class GPUs. Raising the Driving FPS needs more VRAM.

So it's usable for experiments, short clips and offline generation on consumer cards. Smooth live streaming needs datacentre hardware or TensorRT work. For a different trade-off, [Loxi-Edit](loxi-edit.md) replaces the *whole person* in a live stream, with about 397 ms latency on four workstation GPUs.

## Cautions

- **Licences beyond Apache.** The code is Apache-2.0, but the bundled Stable Diffusion components come with their own licence terms, so check them for commercial use.
- **Consent.** Animating a real person's photo can impersonate them. Use your own face, or one you have consent for, and label AI-generated streams.

## See Also

- [Loxi-Edit](loxi-edit.md)
- [Open-source digital humans](open-source-digital-humans.md)
- [GNM](../ai-3d-and-motion/gnm.md)
