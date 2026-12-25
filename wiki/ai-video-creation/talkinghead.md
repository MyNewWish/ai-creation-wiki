# talkinghead (Ampixa): one photo + speech → lip-synced talking video, 169 MB, real time on a 4 GB laptop GPU

> Sources: Ampixa, talkinghead GitHub README and repository metadata, collected 2026-12-25; AIGC Studio (WeChat), "热门开源数字人推荐 | Talkinghead：让任何照片都能说话", 2026-12-25
> Raw: [talkinghead-readme](../../raw/ai-video-creation/talkinghead-readme.md); [2026-12-25-talkinghead-169mb-ditto-student](../../raw/ai-video-creation/2026-12-25-talkinghead-169mb-ditto-student.md)
> Updated: 2026-12-25

## Overview

talkinghead (Ampixa/talkinghead, **Apache-2.0**) takes **one portrait photo and a speech clip** and renders a lip-synced talking-head video, with controls for emotion, head motion and gestures. It is a **distilled student of Ant Group's Ditto**: the same look, much cheaper to run. The real-time model set is a 172.9 MB download on Apple silicon or 168 MB for NVIDIA, and the full-quality set is 248 MB.

**Status at collection:** 128 stars (111 when the article was written). Created 2026-11-26, last push 2026-12-16. It supports **English and Nepali** only. Ways to run it:
- a CLI: `talkinghead photo.jpg speech.wav -o out.mp4`;
- a Python API: `Avatar(photo).speak(wav, out)`;
- a local web app;
- a ComfyUI node (voidash/ComfyUI-talkinghead);
- a browser demo on WebGPU that uploads nothing.

The article's thesis: the barrier for digital humans is shifting from "is there a model" to **"does it run on the user's machine"**, and talkinghead gets there through distillation and deployment engineering rather than a new architecture.

## Speed and size

The article notes these figures come from the README and model card and weren't reproduced independently.

| Device | Render loop per frame |
|---|---|
| Apple M4 Pro (Core ML) | 36.5 ms (about 27 fps) |
| Apple M3 Pro | 39.9 ms (25 fps) |
| RTX 3050 Ti laptop, 4 GB (TensorRT) | 40.3 ms median; the network part alone 25.7 ms |
| Browser (WebGPU, M4 Pro) | about 245 ms, so a 10-second clip takes about a minute: not real time |

- **Whole-call times:** a full `speak()` call on the M4 Pro took 10.47–10.50 s the first time and 7.47–7.54 s the second (213 frames). On the RTX 3050 Ti, an 8.5 s clip took 10.6 s, and the first TensorRT engine build takes about 3 minutes.
- **Windows without TensorRT:** a newer ONNX Runtime path on DirectML ran at 113–123 ms per frame, against 1.8–2.0 s on the CPU.
- **Silent loops:** `blink()` and `idle()` make looping silent clips for chat avatars to play while the speech renders.

## How it got small

1. **Student distillation.** The speech encoder, motion generator and warp network are retrained as smaller students that imitate Ditto. Ditto's appearance, motion-extraction and stitching weights are kept, so the cut falls on the expensive inference, not on what decides the look. The full-quality tier keeps the original decoder; the real-time tier uses a pruned one.
2. **Backend selection per device.** `avatar.device_report()` measures the render network for about 2 seconds, then picks:
   - **Core ML** on Apple silicon;
   - **TensorRT** on NVIDIA, built from ONNX on first use and cached per GPU;
   - **ONNX Runtime** on DirectML or CPU on Windows, whichever measures faster.

   Within 40 ms per frame counts as real time; anything slower is offline. **The Neural Engine decoder is verified on every load** and falls back to the GPU when its output doesn't match. On the tested M2 Ultra and M3 Pro, its output was wrong.
3. **Published quality gates.** An optimisation ships only if 8 clips pass frame-by-frame comparison at 40 dB or more per frame, with lip-sync (LSE-C) loss no worse than -0.1 on average and -0.3 per clip. **Failures go in the tables too.** For example, fp16 and int8 conversions reached only 39.94–39.98 dB and 19.23–19.36 dB, and a Core ML to ORT CPU swap on the M4 Pro went from 112.8 to 2363.1 ms per frame.

The article singles out the last two habits as worth copying for any local-AI product: verify accelerator output on every load, and publish every combination that failed.

## Compared with other lip-sync tools

Early real-time build, 12 HDTF clips, one RTX 4090:

| | talkinghead | Ditto | Wav2Lip | LatentSync | real video |
|---|---|---|---|---|---|
| SyncNet LSE-C | 7.94 | 8.38 | 9.59 | 9.97 | 8.75 |
| Identity similarity | 0.96 | 0.96 | 0.90 | 0.91 | — |
| Pipeline time per frame | 43.4 ms | 69.9 ms | 85.0 ms | 552 ms | — |
| Peak VRAM | 1.16 GiB | 1.26 GiB | 19.5GB | about 14GB | — |

**Read it carefully.** Wav2Lip and LatentSync dub a *real video*, which already has real head motion; talkinghead and Ditto animate a *still photo*, a different task. The talkinghead column is also an **unreleased successor renderer**, not the current release. So the table shows talkinghead is cheap, not that it syncs lips better.

## Limits

- **Languages:** English and Nepali only.
- **Photo choice matters.** Use a front-facing, closed-mouth photo. A toothy smile can stop the mouth from fully closing. Side faces, large heads, heavy-brushstroke or bearded paintings, and small faces in full-body shots can fail.
- **Lip sync trails Ditto.** Over 7 clips the real-time tier's LSE-C change versus Ditto is -0.51 (lower bound -0.77), which misses its own -0.25 gate; it shipped on visual review. In a small-face case it scored 4.91 against Ditto's 5.12.
- **Video dubbing** is experimental and not usable yet.
- **Untested hardware:** base M1/M2, AMD GPUs, Intel integrated graphics and Pascal cards. One GTX 1650 run on a shared host failed the gate.
- **Responsible use.** Output MP4s carry an "AI-generated video" metadata tag, but it's easy to strip and is **not a watermark**. Say the video is AI-generated when you publish it, and only animate people who have agreed to it.

## See Also

- [Five open-source digital humans](open-source-digital-humans.md)
- [Mesh Avatar Studio](../ai-3d-and-motion/mesh-avatar-studio.md)
- [ZONOS3-Small](../speech-and-voice/zonos3-small.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [Four open TTS models tested on one RTX 3090](../speech-and-voice/four-open-tts-models-tested.md): IndexTTS-2.5, CosyVoice 3, Qwen3-TTS 0.6B, Fish S2 Pro; emotion, timbre drift, speed, VRAM, licences
