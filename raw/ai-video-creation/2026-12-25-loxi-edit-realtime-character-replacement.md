# Soul AI Lab 团队开源 1.3B 流式模型 Loxi-Edit，41 FPS 实时替换直播人物 (Soul AI Lab open-sources Loxi-Edit, real-time live-stream character replacement)

> Source: https://mp.weixin.qq.com/s/9y57GgDNcliTsh7SPoCQSQ
> Collected: 2026-12-26
> Published: 2026-12-25 (WeChat account 赛博脉动NextPulse)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. Paper: "Loxi-Edit: Real-Time Reference-Guided Character Replacement for Live Video Streams", arXiv:2612.12697. GitHub Soul-AILab/Loxi-Edit: Apache-2.0, 680 stars, created 2026-12-07, last push 2026-12-09; Hugging Face Soul-AILab/Loxi-Edit weights Apache-2.0.

## Facts the wiki cites

- From one reference image, replaces the person in a live camera stream with another character (an anime character or a panda) while keeping motion, lip movement and the room background. Released 2026-12-08: a 36-page report, 1.3B four-step streaming inference code, a browser live demo and Apache-2.0 weights.
- On four RTX PRO 6000 cards at 480×832 it sustains 41 FPS; on a 24 fps stream the steady-state average latency is 397 ms.
- Benchmarks (100 short and 100 long clips): MLLM-Score 4.397 short and 4.372 long, ahead of closed streaming XMax-X2.0 (4.300 / 4.205) and Vidu S2 Editing (4.199 / 4.136) and open JoyAI-Video-Edit (3.705 / 3.412). Lip sync Sync-C 1.315 versus XMax 0.843 and Vidu S2 0.451. Expanded blind test (40 clips, 20 raters, 800 votes): Loxi-Edit 41.67%, Vidu S2 36.46%, XMax 20.83%, JoyAI 1.04%.
- Method: starts from Bernini-R-1.3B, four denoising steps. Dual-stream asymmetric attention: the driving frame serves only the current frame and isn't cached, cutting per-layer history from 7 to 4 frames' worth of tokens and attention compute by about a third. Two-GPU pipeline (high-noise steps 1000/750 on one, low-noise 500/250 on the other) with Stage-Local Forcing reusing a cleaner local history at no extra cost: short-clip score 3.609 to 4.307, then 4.397 with cross-timestep fine-tuning.
- Data: from about 1 million talking and dance videos, paired synthetic videos of two different characters doing the same motion; Qwen3-VL-Plus checks; 8,081 of 32,352 image-edit pairs passed (24.98%); 61,176 initial triplets; a 14B offline teacher refined targets over three rounds; scene preservation 4.490 to 4.840.
- Cost: the 41 FPS uses four high-end workstation GPUs (one VAE encode, two DiT stages, one VAE decode); per-chunk serial path about 272 ms plus a 125 ms input buffer (the 3D VAE needs 4 real frames) gives 397 ms, before network and upscaling. Suited to live costume swaps and content production rather than instant face-to-face reaction.
- The repo includes a vLLM FP8 route, an MXFP8 quantisation branch and a browser live-recording demo on port 7860.
