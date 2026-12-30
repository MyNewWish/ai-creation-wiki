# A fully local short-film pipeline on one 16 GB GPU: Z-Image-Turbo → MiniMax H3 (Tela + AnyFlow2) → CosyVoice2

> Sources: 新想智成 (WeChat), "本地 AI 视频生成全链路实战：MiniMax H3 + Z-Image + CosyVoice2", 2026-12-27 (author's own measurements on an RTX 4060 Ti 16GB); GitHub metadata for Tela, AnyFlow and Z-Image, collected 2026-12-28
> Raw: [2026-12-27-local-16gb-h3-zimage-cosyvoice2-pipeline](../../raw/ai-video-creation/2026-12-27-local-16gb-h3-zimage-cosyvoice2-pipeline.md)
> Updated: 2026-12-30

## Overview

A hands-on build log of a **multi-shot AI short made entirely on one RTX 4060 Ti 16GB**, with no cloud GPU. It produced 5 shots of 5.17 秒 each, H.264 video plus separate WAV narration, in **about 15 分钟 of local GPU time**. It's the most concrete answer in this wiki to the question of what runs on a 16 GB card.

| Stage | Tool | Peak VRAM | Time |
|---|---|---|---|
| Script → 5-shot JSON | Any text LLM API | 0 | ~26s |
| First frame per shot | **Z-Image-Turbo** (Apache-2.0), 1024×1024, 9 steps | ~14.1 GB | ~35s per image |
| Video per shot | **MiniMax H3 + AnyFlow2 ref2va LoRA**, 4 steps, run in **Tela** | ~14 GiB (whole card) | 127s–152s per 5.17 s shot |
| Narration | **CosyVoice2-0.5B** (Apache-2.0), zero-shot clone | ~2.6 GB | ~18s per line |

**The one rule on 16 GB:** the three local heavy jobs (Z-Image, H3, CosyVoice2) **run one after another, never together**. Before each one, check that free VRAM is at least 13.5 GB.

## The speed-up: Tela instead of ComfyUI

**Tela** (sfumato-ai/tela, licence not detected by GitHub, 3280 stars) is a C++20/CUDA single binary for H3, with no Python. `tela doctor` checks the GPU, CUDA and how many models it found. With the same settings, one shot took **126.9s in Tela against about 30 分钟 in ComfyUI**, 14 倍 faster. The 126.9s breaks down as:
- 47.6s cold model load;
- 57.9s for 4 sampling steps at 1024×576 and 124 frames;
- 15.1s video decode;
- 0.6s audio encode.

**RTX 40-series (Ada, sm_89) can't run NVFP4,** so don't copy Blackwell configs. The working set:
- **DiT and text encoder:** INT4 (w4a8). The NVFP4 text encoder (15.69 GB) failed on the 40-series; the INT4 one is 14.73 GB.
- **Video VAE:** INT8 decode. **Audio VAE:** FP32.
- **AnyFlow2 LoRA:** load it with `:branch`, because `:fold` errors on pre-quantised checkpoints.
- **Sampler:** `--sampler euler --steps 4 --cfg 1.0 --shift 12/3 --spark on`.

## Keeping the character consistent across shots

1. **Z-Image first frame as the reference.** It becomes Reference Image 1, the character's look for every shot. Prompts are English, 80–120 words, film-still style, with no on-screen text.
2. **A six-part H3 prompt:** `subject_definitions` / `summary` / `retention_analysis` / `detailed_description` / `overall_soundscape` / `non_diegetic_music`.
3. **`subject_definitions`** fully describes the lead's look. **`retention_analysis`** states that the character's features are kept. **`detailed_description`** covers only continuous action within the shot, with no cuts.

## Narration that fits the shot

CosyVoice2 clones a voice from a 3–10 second reference clip and its transcript. A loop fits each line to the shot length:
1. Start at speed 0.92.
2. If the line runs too long, add 0.06; if too short, subtract 0.05.
3. Stop after up to 6 tries.

A 7.8s line took 18.5s to make (peak 2,602 MiB, 24 kHz mono). H3's own ambient audio was nearly silent in quiet scenes (about -67 dB), so narration is made separately and merged with FFmpeg.

## Budget and alternatives

- **Disk:** about 55 GB for H3 (INT4 and the LoRA), about 31 GB for Z-Image, plus 50 GB+ of temp space. Keep the models in use on an SSD.
- **RAM:** 16 GB minimum, 32 GB recommended.
- **Lighter video:** Wan2.2-TI2V-5B used about 13.4 GB and took ~102 秒 for a 3-second 640×480 clip at 20 steps. It has no native audio.
- **Licences:** Z-Image, CosyVoice2 and AnyFlow2 are Apache-2.0. **MiniMax H3 is under its community licence**, so read it before commercial use. Tela's licence wasn't detected by GitHub; check it before you redistribute anything.
- **ComfyUI gotcha:** start it directly in the background. Piping its output through `| head` can stop sampling when the pipe closes.

## How it fits the rest of the wiki

- **Three ways to run H3 on a consumer card:** [FreeVideo](freevideo.md) (8 GB VRAM, distilled 8-step, ComfyUI), Tela (this page: INT4, 4-step AnyFlow2) and [IV Studio](iv-studio.md) (works with 16 GB).
- **Faster decoding on long clips:** [LiveVAE](livevae.md).
- **Other voices:** CosyVoice 3, the newer model, was the fastest voice in [Four open TTS models tested](../speech-and-voice/four-open-tts-models-tested.md).

## See Also

- [MiniMax H3](minimax-h3.md)
- [FreeVideo](freevideo.md)
- [LiveVAE](livevae.md)
- [NVAI-open](nvai-open.md): a desktop studio for the same kind of local film work
- [Four open TTS models tested](../speech-and-voice/four-open-tts-models-tested.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [MAGI-2-ComfyUI](magi-2-comfyui.md): run the 482B MAGI-2 audio-video model locally at ~8 GiB VRAM by NVMe expert streaming (non-commercial licence)
- [Qwen-Image-2.1](qwen-image-2-1.md): one 7B model for text-to-image, multi-reference editing and transparent RGBA images (non-commercial Qwen Research License)
