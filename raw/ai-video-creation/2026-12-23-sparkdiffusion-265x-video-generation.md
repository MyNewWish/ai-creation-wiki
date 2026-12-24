# 视频生成提速265倍！开源神器SparkDiffusion (Video generation 265× faster: SparkDiffusion)

> Source: https://mp.weixin.qq.com/s/KVUkEtbf5tbL4YgxslYFdw
> Collected: 2026-12-24
> Published: 2026-12-23 (WeChat account yes Agent AI; image post with caption)

> **Note:** The caption is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers.

## Facts the wiki cites

- Open-sourced by Alibaba with Tsinghua and Peking University; cuts a 5-second video from an hour of waiting to 1.3 秒 (1.3 seconds).
- Combines sparse attention, few-step distillation and FP8 quantisation into one system; 50 sampling steps cut to 3–4; up to 265 倍 faster. Runs on a single 5090; code and weights fully open.
- The hard part is the "high-sparsity trap": pushing sparsity from 90% to 97% leaves only 3% of the compute; training loss keeps falling, but generated videos show broken figures and twisted backgrounds; more data and more training don't fix it.
- The team got past it with staged sparsity warm-up; measured quality is nearly indistinguishable from the dense baseline.
- It ships SparkStreamer, which streams long video with stereo audio chunk by chunk.
- Not plug-and-play: needs Linux, CUDA setup and downloading large weights yourself. SparkStreamer is based on MiniMax-H3, so check its terms before commercial use.
