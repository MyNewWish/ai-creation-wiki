# LiveVAE (MeiGen-AI/LiveVAE): Hugging Face model card excerpt

> Source: https://huggingface.co/MeiGen-AI/LiveVAE (README.md, last modified 2026-12-23)
> Collected: 2026-12-26
> Published: 2026-12-23 (paper arXiv 2611.34912; code github.com/MeiGen-AI/LiveVAE)

> **Note:** Mixed licence (wan2.2 weights Apache-2.0; h3 and h3_fp8 weights under the MiniMax H3 Community License Agreement), so the card is excerpted, not snapshotted; this excerpt paraphrases the facts the wiki cites, keeping names and numbers. Code repository MeiGen-AI/LiveVAE: Apache-2.0, 54 stars, created 2026-11-24, last push 2026-12-23.

## Facts the wiki cites

- A streaming video VAE: encoder and decoder built on causal window attention, distilled from a pretrained video VAE and keeping its latent space, so it replaces the original encoder and decoder directly with no change to the diffusion model. State is a one-frame K/V cache, so memory stays constant however long the video is.
- In the MiniMax-H3 latent space on one NVIDIA H100: 5.2–6.2× faster encoding, 3.0–3.3× faster decoding with higher PSNR, up to 13.4× faster end to end with the code repository's inference optimizations; half the memory: 4.4 GB against 8.8 GB at 480p, and 14.1 GB at 2160p. Trained at 480p and 720p, runs up to 2160p without finetuning.
- Files: h3/ (MiniMax-H3, BF16), h3_fp8/ (fine-tuned for FP8 with quantization-aware training; not interchangeable with h3/), wan2.2/ (Wan2.2 TI2V-5B); encoders 1.5 GB or 2.4 GB, decoders 2.4 GB or 2.2 GB; all models 13 GB. For generation the decoder alone is enough.
- Limitations: a perceptual quality gap remains; on MiniMax-H3 PSNR is higher but LPIPS is worse (0.054 against 0.041 at 480p, 0.034 against 0.029 at 2160p); on Wan2.2 PSNR is 0.5–1.6 dB below the official VAE (1.4–2.2 dB on 89-frame clips). Dense texture, small text, small faces and fast motion can blur. In text to video on MiniMax-H3, VBench-2.0 Human Fidelity (0.784 against 0.830) and Physics (0.781 against 0.802) stay below the official decoder.
- Licence: wan2.2/ Apache License 2.0; h3/ and h3_fp8/ subject to the MiniMax H3 Community License Agreement, including its territorial and use restrictions.
