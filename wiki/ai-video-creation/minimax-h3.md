# MiniMax H3 (video model)

> Sources: hollisorg/iv-studio README; FlashML-org/FreeVideo README; shijue-aid/aid-studio README; AIPowerGrid/openfield README, all collected 2026-12-10
> Raw: [iv-studio-readme](../../raw/ai-video-creation/iv-studio-readme.md); [freevideo-readme](../../raw/ai-video-creation/freevideo-readme.md); [aid-studio-readme](../../raw/ai-video-creation/aid-studio-readme.md); [openfield-readme](../../raw/ai-video-creation/openfield-readme.md)
> Updated: 2026-12-31

## Overview

MiniMax H3 is an open-weight video generation model from MiniMax, published on Hugging Face as `MiniMaxAI/MiniMax-H3`. It is the common backbone of this topic: nearly every tool ingested here either runs H3 locally, calls a hosted H3 API, or has sponsors selling H3 inference. This page collects what the tool READMEs say about it; no MiniMax primary source has been ingested yet.

## Capabilities (as seen through the tools)

- **Inputs:**
  - text
  - reference pictures, video and audio
  - first and last frame
  - continuing a video (IV Studio's four shot modes)
- **Image model.** H3 also does stills: "H3 Image" in FreeVideo v0.5.0, and H3 stills in IV Studio.
- **LoRAs.** A community LoRA ecosystem exists. IV Studio browses Civitai's MiniMax H3 LoRAs. Openfield uses a Character Swap LoRA and camera-move LoRAs on H3's first-and-last-frame model.
- **Hardware:**
  - IV Studio is tested on 24 GB VRAM (RTX 4090) and needs about 60 GB of disk for the H3 models.
  - FreeVideo's distilled 8-step VDN-H3 runs in as little as 8 GB of VRAM and 16 GB of RAM.
- **Hosted APIs.** Chinese hosted H3 APIs advertised in sponsor blocks quote prices such as 768P 低至 0.01 元/秒 (AID Studio README).

## Licence

Per IV Studio's README, MiniMax H3 is under the **MiniMax H3 Community Licence**. It covers use worldwide *except* the EU, the UK, South Korea and the USA, where a licence from MiniMax is needed. IV Studio additionally requires agreeing to terms of use carrying MiniMax's use restrictions before the first H3 render. FreeVideo's model weights also fall under the MiniMax H3 Community License.

## Tools in this wiki that use H3

- [FreeVideo](freevideo.md): low-VRAM local inference engine (ComfyUI plugin)
- [LiveVAE](livevae.md): streaming drop-in VAE for the H3 latent space, faster and lower-memory at a small perceptual-quality cost
- [IV Studio](iv-studio.md): desktop film studio, "Powered by MiniMax H3"
- [Openfield](openfield.md): person swap, new background and talking-photo features
- [ArtCraft](artcraft.md): MiniMax H3 in its hosted video model list
- [OpenMontage](openmontage.md): "MiniMax / H3" among its video providers
- [Toonflow](toonflow-app.md), [AID Studio](aid-studio.md), [ArcReel](arcreel.md): hosted-H3 sponsors

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [SeaArt (海艺互娱)](seaart.md): commercial platform that offers MiniMax H3 among many hosted models
- [OpenTV](opentv.md), which routes cheap shot rendering to MiniMax H3
- [shuohao-skills](shuohao-skills.md): storyboard skill exporting H3 production packs
- [ComfyTV](comfytv.md): ComfyUI canvas shipping MiniMax H3 workflows and an h3-cinematic-director skill
- [SparkDiffusion](sparkdiffusion.md): up to 265× faster Wan video via sparse attention + few-step distillation + FP8; SparkStreamer streams H3 video with stereo audio
- [LiveVAE](livevae.md)
- [closerAI flowStudio Pro](closerai-flowstudio-pro.md): vendor canvas workstation with an H3 Studio
- [NVAI-open](nvai-open.md): local studio that uses MiniMax H3, incl. Blender grey blocking → H3 shot
- [Local short-film pipeline on one 16 GB GPU](local-16gb-short-film-pipeline.md): Z-Image-Turbo → H3 in Tela (INT4, 4-step AnyFlow2, ~127 s/shot) → CosyVoice2; run jobs one at a time
- [MAGI-2-ComfyUI](magi-2-comfyui.md): run the 482B MAGI-2 audio-video model locally at ~8 GiB VRAM by NVMe expert streaming (non-commercial licence)
- [Ming-Image-0.2-Design](ming-image.md): 6B MIT design model with exact text rendering, top open-weights model on Artificial Analysis; needs an 80 GiB GPU
- [OpenDirector](opendirector.md): Apache-2.0 model-neutral video workbench where you and your agent edit the same project (Chat/Canvas, CLI, MCP, local models)
