# 提速13.4倍还不改模型？minimaxH3视频生成VAE迎来“流式外挂” (13.4x faster without changing the model: a streaming VAE for MiniMax H3)

> Source: https://mp.weixin.qq.com/s/OSDvzuaUNaQFzhlXkFPOqw
> Collected: 2026-12-26
> Published: 2026-12-26 (WeChat account 产品经理逛世界, author JimmyMo / closerAI)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. The author's paid membership site, online-platform referral codes and product promotion are omitted.

## Facts the wiki cites

- Two community VAE directions for MiniMax H3: MINIMAXH3 CrispVAE (a sharpening, detail-enhancing whole-clip decoder) and LiveVAE (causal-window streaming encode and decode for speed).
- LiveVAE-Opt (fused attention kernels, regional compilation, FP8 feed-forward path): 720p end to end 11.2x faster, 1080p up to 13.4x. At the 720p benchmark PSNR 34.74 dB versus 34.31 dB for the official VAE.
- The author converted the H3 FP8 encoder and decoder to int8, about 1.9G for both (the FP8 pair is about 3G), placed them in the ComfyUI VAE folder, and wrote a custom node, because swapping the files into an existing workflow doesn't work on its own; demonstrated in a HYPERFLOWH3 workflow. Gains are larger on long videos.
