# Anima (circlestone-labs) model card and licence: excerpt

> Source: https://huggingface.co/circlestone-labs/Anima (README.md model card, LICENSE.md and Hugging Face API metadata)
> Collected: 2026-12-22
> Published: repository created 2026-01-29; last modified 2026-12-02

> **Note:** The model and its card are under the CircleStone Labs Non-Commercial License v1.2, not a permissive licence, so the card is not reproduced in full. This excerpt paraphrases the facts the wiki cites, keeping names and numbers, with a few short quotes.

## Facts the wiki cites

- Hugging Face metadata at collection: 2774917 downloads (recent-period count shown by the API), 2797 likes; library diffusion-single-file; base_model nvidia/Cosmos-Predict2-2B-Text2Image; license_name circlestone-labs-non-commercial-license.
- Anima is a 2 billion parameter text-to-image model made by CircleStone Labs with Comfy Org. Focused mainly on anime concepts, characters and styles, also other non-photorealistic content. Quote: "will not work well at realism".
- Training: several million anime images and about 800k non-anime artistic images; no synthetic data; anime data knowledge cut-off September 2025. Non-anime data from LAION-POP (ye-pop version) and DeviantArt, filtered to exclude photos.
- Versions: Anima-Base (pretrained, unrefined; train LoRAs on it); Anima-Aesthetic (fine-tuned for consistency and a higher-quality default style; v1.0b is an alternate aesthetics-only finetune); Anima-Turbo (distilled for speed; CFG 1 and 8-12 steps; more stable, strong default style, less diversity). The author recommends starting with Anima-Turbo. Files in the repo include anima-base-v1.0, anima-aesthetic-v1.0/v1.0b/v1.1, anima-turbo-v1.0/v1.1/v1.2/v1.2b, and preview versions.
- ComfyUI native support; files: anima-base-v1.0.safetensors in models/diffusion_models, qwen_3_06b_base.safetensors in models/text_encoders, qwen_image_vae.safetensors in models/vae (the Qwen-Image VAE).
- Settings: resolutions between 512^2 and 1536^2 pixels; 30-50 steps, CFG 4-5; samplers er_sde (neutral default), euler_a (softer, 2.5D tendency), dpmpp_2m_sde_gpu (more variety), euler (good with Turbo and Aesthetic).
- Prompting: Danbooru-style tags, natural language, or both. Lowercase tags with spaces; score tags keep underscores. Positive prefix "masterpiece, best quality, score_7, safe, "; recommended negative includes worst quality, low quality, score_1, score_2, score_3. Artist tags need an @ prefix. Prompt weighting needs higher weights than SDXL, e.g. (chibi:2). Tag order: quality/meta/year/safety, then 1girl/1boy, character, series, artist, general tags. Safety tags: safe, sensitive, nsfw, explicit. For Aesthetic, don't use score_* tags. Natural language: at least 2 sentences; name a character then describe their appearance.
- Limitations: doesn't do realism well (intended); may generate undesired content with short prompts, so use safety tags; weak at text rendering beyond single words or short phrases; the base version's default style is plain.
- Finetuning: don't train the LLM adapter (llm_adapter_lr=0 in diffusion-pipe); low learning rate, start at 2e-5 for a rank 32 LoRA.
- Hosted on CivitAI, TensorArt and other platforms.
- Licence: CircleStone Labs Non-Commercial License; the model and derivatives (including LoRAs) only for non-commercial purposes; also a Derivative Model of Cosmos-Predict2-2B-Text2Image under the NVIDIA Open Model License. The restriction applies to the model, not outputs: generated images may be used commercially. Allowed examples: selling images, paid commissions, concept art or assets for a paid game or visual novel, individuals selling derivative weights. Disallowed without a separate licence: a paid API, a paid online generation platform, embedding the weights in a monetized game or product, powering a feature of a monetized product.

## From the WeChat article that prompted this ingest

> Source: https://mp.weixin.qq.com/s/loxzG9rAyO7UqVVCo0elUQ (AIGC Studio, 2026-12-21; author's copyright, not reproduced)

- Headline claims 2B parameters and local creation on an 8GB graphics card (the model card gives no VRAM figure).
- Links a Turbo LoRA on CivitAI and repeats the ComfyUI file placement.
- Its body also claims the model handles realistic portraits well, contradicting the model card.
