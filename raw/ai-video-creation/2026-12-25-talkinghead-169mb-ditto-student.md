# 热门开源数字人推荐 | Talkinghead：让任何照片都能说话，仅169MB权重、笔记本4G显存可实时 25fps渲染

> Source: https://mp.weixin.qq.com/s/kyiOOmldbgYei4XaJek00Q
> Collected: 2026-12-25
> Published: 2026-12-25 (WeChat account AIGC Studio)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. The article says its figures come from the repository README and model card and were not independently reproduced. Follow/QR promo text omitted.

## Facts the wiki cites

- One photo plus a speech clip gives a lip-synced talking video; the whole model is 169MB, runs at 25fps on a 4GB-VRAM laptop GPU, works in a browser and keeps data local. It is a student version of Ant Group's Ditto, Apache-2.0.
- The framing: the barrier for digital humans is moving from "is there a model" to "does it run on the user's machine". Original Ditto looks good but is costly to run; Wav2Lip and LatentSync need a real video as input or a lot of VRAM.
- Released by the Ampixa team on 2026-11-26; 111 stars at the time of writing.
- Benchmarks quoted: Apple M4 Pro render loop 36.5 ms per frame (about 27fps); M3 Pro 39.9 ms (25fps); Windows laptop RTX 3050 Ti (4GB) TensorRT 40.3 ms per frame, network part only 25.7 ms. Downloads: Apple 172.9MB, NVIDIA 168MB, full-quality 248MB. Peak VRAM about 1.7GB. Browser version uses WebGPU, uploads nothing, but is not real time (M4 Pro about 245 ms per frame; a 10-second clip takes about a minute). Languages: English and Nepali.
- Links: ComfyUI node voidash/ComfyUI-talkinghead; base antgroup/ditto-talkinghead; training log TRAIN.md.
- Method 1, student distillation: the speech encoder, motion generator and warp network are trained as smaller students imitating Ditto; both tiers keep Ditto's appearance, motion-extraction and stitching weights; the full-quality tier keeps the original decoder, the real-time tier uses a pruned decoder. TRAIN.md explains why the emotion-controlled motion model and real-time renderer shipped although they missed numeric gates.
- Method 2, backend selection: avatar.device_report() measures the render network for about 2 seconds and picks a tier. Apple Silicon uses Core ML; the decoder first tries the Neural Engine but its output is checked on every load and falls back to CPU+GPU or GPU if it doesn't match; on the tested M2 Ultra and M3 Pro the Neural Engine decoder output was wrong. NVIDIA builds a TensorRT engine from ONNX on first use and caches it per GPU. Windows without TensorRT measures DirectML vs CPU via onnxruntime-directml. Within 40 ms per frame counts as realtime, otherwise offline.
- Method 3, quality gates: 8 clips compared frame by frame, every frame at least 40dB, mean LSE-C change no worse than -0.1 and each clip no worse than -0.3. Failures are published too: fp16/dynamic int8 conversions reached only 39.94–39.98dB and 19.23–19.36dB; on M4 Pro, Core ML to ORT CPU went from 112.8 to 2363.1 ms per frame and failed.
- Full speak() call on M4 Pro: first 10.47–10.50 s, second 7.47–7.54 s (213 frames). RTX 3050 Ti: an 8.5 s clip took 10.6 s; first TensorRT engine build about 3 minutes. Peak parent RSS on M4 Pro 943–961MB.
- Small-face Nepali case LSE-C: talkinghead 4.91 vs original Ditto 5.12.
- Comparison (early real-time build, 12 HDTF clips, one RTX 4090): SyncNet LSE-C talkinghead 7.94, Ditto 8.38, Wav2Lip 9.59, LatentSync 9.97, real video 8.75; identity similarity 0.96 / 0.96 / 0.90 / 0.91; per-frame pipeline time 43.4 / 69.9 / 85.0 / 552 ms; peak VRAM 1.16GiB / 1.26GiB / 19.5GB / about 14GB. Caveat: Wav2Lip and LatentSync dub real video (with real head motion) while talkinghead and Ditto animate a still photo, so the tasks differ; and the talkinghead column is an unreleased successor renderer, not the current release.
- Limits: only English and Nepali; needs a front-facing, closed-mouth photo; a toothy smile can slip past the warning so the mouth never fully closes; large heads, side faces, heavy-brushstroke or bearded paintings and small faces in full-body shots can fail; video dubbing mode is marked experimental and not usable. Real-time tier LSE-C change vs Ditto over 7 clips is -0.51 (lower bound -0.77), missing the -0.25 gate; accepted on visual review. Untested: base M1/M2, AMD GPUs, Intel integrated graphics, OpenVINO CPUs, real Pascal cards; one GTX 1650 test on a shared host only reached 10.03dB with all 8 frames below 40dB.
- Responsible use: each output MP4 gets a comment=AI-generated video tag, which is easy to strip and is not a watermark; you must disclose AI generation when publishing.
- Next steps listed: mature the video-dubbing mode and finish the full comparison with original Ditto.
