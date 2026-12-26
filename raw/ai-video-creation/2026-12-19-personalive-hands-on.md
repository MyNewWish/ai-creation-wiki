# 12GB 显存跑无限长人像动画，直播数字人天塌了 (Infinite-length portrait animation on 12GB VRAM)

> Source: https://mp.weixin.qq.com/s/2lRI4NkncX1x1bS0gbaXUw
> Collected: 2026-12-26
> Published: 2026-12-19 (WeChat account Ning说)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. GitHub metadata at collection: GVCLab/PersonaLive 4448 stars, Apache-2.0, created 2025-11-25, last push 2026-12-18 (CVPR 2026); okdalto/ComfyUI-PersonaLive 144 stars, Apache-2.0.

## Facts the wiki cites

- PersonaLive is a diffusion framework for real-time live-streaming portrait animation: from one reference portrait and a driving video or webcam it generates infinite-length, streamable talking-head video with lip shape, expression and head pose following. It has an online-inference WebUI (upload image, Fuse, start), full three-stage training code (image-level warm-up, adversarial refinement, temporal-module fine-tuning), a ComfyUI plugin (ComfyUI-PersonaLive), and full-body animation and editing added in 2026-08.
- Local weights about 14.5 GB: base parts (sd-image-variations-diffusers UNet 3.2 GB, CLIP image encoder 1.2 GB, sd-vae-ft-mse 0.3 GB) plus PersonaLive parts (reference_unet 3.3 GB, denoising_unet 4.7 GB, temporal_module 1.7 GB, motion_encoder 0.2 GB, motion_extractor 0.1 GB, pose_guider 4 MB).
- Requirements: Conda, Python 3.10, requirements_base.txt; WebUI needs Node.js 18+; TensorRT acceleration needs requirements_trt.txt and PyCUDA, with H100 as the official example device. 12GB VRAM is the tier for streaming long video.
- The author's test on a 3090 with 24GB VRAM and 128GB RAM: Driving FPS set to 4 (higher needs more VRAM); the portrait followed their face but was noticeably choppy, not smooth. The author believes the promo smoothness is likely from H100-class GPUs.
