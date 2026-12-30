# Anima (CircleStone Labs): a 2B anime and illustration image model, non-commercial weights

> Sources: circlestone-labs/Anima Hugging Face model card, licence and API metadata, collected 2026-12-22; AIGC Studio (WeChat), "开源动漫生成神器Anima！仅2B参数，8GB显卡本地轻松创作…", 2026-12-21
> Raw: [anima-model-card-excerpt](../../raw/ai-video-creation/anima-model-card-excerpt.md)
> Updated: 2026-12-30

## Overview

Anima is a **2 billion parameter text-to-image model** from CircleStone Labs and Comfy Org, built on NVIDIA's Cosmos-Predict2-2B-Text2Image. It targets **anime characters, concepts and styles**, plus other non-photorealistic art. The card says plainly that it "will not work well at realism".

- **Training data:** several million anime images and about 800k non-anime artistic images (LAION-POP's ye-pop set and DeviantArt, with photos filtered out). No synthetic data was used, and the anime data's knowledge cut-off is September 2025.
- **Popularity:** at collection Hugging Face showed 2797 likes.
- **Hardware:** the WeChat article sells it as running on an 8GB graphics card. The card gives no VRAM figure.
- **Realism:** the article's body also claims good realistic portraits, which the card contradicts.

## Versions and setup

| Version | Use |
|---|---|
| Anima-Base | unrefined, most flexible; **train LoRAs on this** |
| Anima-Aesthetic | fine-tuned for a cleaner default style (v1.1, plus an alternate v1.0b) |
| **Anima-Turbo** | distilled, **CFG 1 and 8–12 steps**; more stable but less diverse. The author recommends starting here |

- ComfyUI supports it natively. You need three files:
  - the diffusion model (e.g. `anima-base-v1.0.safetensors`);
  - the Qwen3 text encoder (`qwen_3_06b_base.safetensors`);
  - the Qwen-Image VAE (`qwen_image_vae.safetensors`).
- Resolutions run from 512² to 1536². For non-Turbo versions, use 30–50 steps at CFG 4–5.
- `er_sde` is the neutral default sampler. `euler_a` gives softer lines, and `dpmpp_2m_sde_gpu` gives more variety.

## Prompting

It accepts Danbooru-style tags, natural language, or both.

- **Tags:**
  - Use lowercase with spaces; only score tags keep underscores.
  - Order them: quality/year/safety, then `1girl`, character, series, `@artist`, then general tags.
  - **Artist tags need an `@` prefix**, or they barely work.
  - Weights need to be higher than SDXL's, e.g. `(chibi:2)`.
- **Suggested prefix:** `masterpiece, best quality, score_7, safe,`. Put low-quality and low-score tags in the negative. Use safety tags (safe, sensitive, nsfw, explicit), because short prompts can drift into unwanted content. Skip score tags on the Aesthetic version.
- **Natural language:** write at least two sentences. When you name a character, also describe what they look like, especially with several characters.
- **Weak spots:** text beyond a word or short phrase, and realism.
- **LoRA training:** don't train the LLM adapter, and use a low learning rate (start at 2e-5 for a rank 32 LoRA).

## Licence: free images, restricted weights

The **CircleStone Labs Non-Commercial License** covers the model and every derivative, LoRAs included. It also carries NVIDIA Open Model License terms through Cosmos. Its key distinction:

- **Outputs are yours to use commercially.** You may sell images, take paid commissions, and make **concept art or assets for a paid game or visual novel**. Individuals may also sell derivative weights.
- **The weights are not.** Without a separate licence you may not run a paid API or paid generation site, **embed the weights in a monetized game or product**, or power a feature of a monetized product.

For game makers, generating sprites or art offline with Anima is allowed. Shipping Anima inside the game is not.

## See Also

- [dsh-image-gen](dsh-image-gen.md): agent image studio that can drive local ComfyUI workflows
- [SeaArt](seaart.md)
- [Toonflow](toonflow-app.md): AI short-drama workbench with ComfyUI support
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [LangCore Live2D Studio](../ai-3d-and-motion/langcore-live2d-studio.md): turn an anime character sheet into a face-tracked 2.5D avatar
- [Qwen-Image-2.1](qwen-image-2-1.md): one 7B model for text-to-image, multi-reference editing and transparent RGBA images (non-commercial Qwen Research License)
- [Ming-Image-0.2-Design](ming-image.md): 6B MIT design model with exact text rendering, top open-weights model on Artificial Analysis; needs an 80 GiB GPU
