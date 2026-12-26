# Loxi-Edit (Soul AI Lab): swap the person in a live camera stream for any character from one reference image

> Sources: 赛博脉动NextPulse (WeChat), "Soul AI Lab 团队开源 1.3B 流式模型 Loxi-Edit，41 FPS 实时替换直播人物，平均延迟 397 毫秒", 2026-12-25; Soul-AILab/Loxi-Edit repository and Hugging Face metadata, collected 2026-12-26
> Raw: [2026-12-25-loxi-edit-realtime-character-replacement](../../raw/ai-video-creation/2026-12-25-loxi-edit-realtime-character-replacement.md)
> Updated: 2026-12-26

## Overview

**Loxi-Edit** (Soul AI Lab, paper arXiv:2612.12697) takes **one reference image** and **replaces the person in a live camera stream** with that character: a different person, an anime character or a cartoon panda. It keeps their motion, lip movement and the room.

The release includes the **1.3B four-step streaming model**, inference code and a browser live demo, **all Apache-2.0** (680 stars at collection). Earlier tools of this kind, such as Wan-Animate and Bernini, were offline: they had to see the whole recorded clip first.

## Speed and quality

- **Throughput: 41 FPS at 480×832**, but on **four RTX PRO 6000** workstation cards (VAE encode, two diffusion stages, VAE decode).
- **Latency: 397 ms steady-state.** About 272 ms is processing and 125 ms is waiting for 4 real frames before the VAE can encode, *before* network time and upscaling. It's fine for live costume swaps and content production, but not instant enough for face-to-face back-and-forth.
- **Benchmarks:** an MLLM score of 4.397 on short and 4.372 on long clips, ahead of closed XMax-X2.0 and Vidu S2 Editing and open JoyAI. Lip sync is clearly better (Sync-C 1.315 against 0.843 and 0.451). In a 4-way human blind test it was preferred 41.67% of the time, against 36.46% for Vidu S2. The throughput figures in the comparison come from different hardware and resolutions, so don't compare them directly.

## How it got real-time

- **Don't cache the driving video.** Each frame's motion is in the current driving frame, so past driving frames aren't kept. That cuts history per layer from 7 to 4 frames' worth and saves about a third of the attention compute.
- **Two-GPU pipeline that reuses cleaner history.** One card runs the high-noise steps and the other the low-noise steps. Each stage's first step reads a history it has already cleaned, at no extra cost. That alone raised the short-clip score from 3.609 to 4.307.
- **Synthetic paired data.** Real videos of two different people making exactly the same moves don't exist. The team generated pairs from about 1 million talking and dance videos, filtered them hard (8,081 of 32,352 image-edit pairs passed) and refined the targets with a 14B offline teacher over three rounds.

## Uses and cautions

- **Uses:** VTuber-style streaming with a drawn character, live costume swaps, and quick character-replacement shots for short drama, all without a mocap rig.
- **Hardware:** the headline speed needs four high-end GPUs. Expect lower frame rates, or offline use, on one consumer card. The repo includes FP8 and MXFP8 quantisation routes.
- **Consent and labelling:** replacing a person in real time can impersonate real people. Use characters you have the rights to, don't present a swapped stream as a different real person, and follow platform rules on AI-altered live video.

## See Also

- [Open-source digital humans](open-source-digital-humans.md)
- [LiveVAE](livevae.md)
- [GNM](../ai-3d-and-motion/gnm.md)
- [PersonaLive](personalive.md): animates a single portrait from a webcam rather than replacing the whole person
