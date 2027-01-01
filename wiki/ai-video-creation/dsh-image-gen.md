# dsh-image-gen: an image studio inside DeepSeek Harness, with batch chat, sketch canvas, GIFs and 500+ prompts

> Sources: shanliuling, dsh-image-gen GitHub README (English) and repository metadata, collected 2026-12-22; 开源星探 (WeChat), "1.7K Star！这个开源项目让 DeepSeek Harness 变成了图像工作站！", 2026-11-25
> Raw: [dsh-image-gen-readme](../../raw/ai-video-creation/dsh-image-gen-readme.md); [2026-11-25-dsh-image-gen-deepseek-harness-image-workstation](../../raw/ai-video-creation/2026-11-25-dsh-image-gen-deepseek-harness-image-workstation.md)
> Updated: 2027-01-01

## Overview

dsh-image-gen (shanliuling/dsh-image-gen, Apache-2.0, TypeScript) is an image-creation plugin for **DeepSeek Harness (DSH)**. DSH is DeepSeek's plugin-everything agent framework, whose native image generation is weak. The plugin lets the DSH agent generate, edit, compare and batch images in chat, and adds a separate Studio for manual control.

At collection it had 2191 stars and was created 2026-08-17. The WeChat article reported over 1700, and a #8 spot on GitHub Trending's TypeScript daily list.

## What it adds

- **Batch from one sentence.** For example, five images for a camping-list post in one uniform hand-drawn style at 3:4. The agent writes one prompt per image and generates up to 10. A failed image doesn't stop the rest, and it reports how many succeeded.
- **A canvas the agent reads.** It is a tldraw infinite canvas:
  - turn a sketch into an image, following its pose and composition;
  - **circle an area to edit only that area**;
  - drop in earlier results as combined references.

  On an HTTPS, non-localhost deployment, tldraw requires your own licence key.
- **GIFs, frame by frame.** With a GIF-capable model (e.g. GPT Image 2.6, via OpenAI or a compatible relay), you can set 2–16 frames and play them at 0.2×–2×. Notes pinned to single frames drive a redraw, saved as a new version.
- **SVG output** from OpenAI or a compatible relay, text-to-image only.
- **500+ prompt library.** It includes a hand-drawn style handbook and the awesome-gpt-image-2 cases. The agent can look them up by name ("style #123"), and browsing costs no tokens.
- **Studio, comparison and gallery.**
  - Studio sets every parameter and returns 1–4 candidates.
  - Comparison runs the same prompt on several models at once.
  - The gallery is per workspace.
  - **Character consistency** keeps a reference subject while changing the scene.
- **Local ComfyUI** with several named workflows, which the agent picks by name.

## Providers

The providers are:

- Google Gemini, OpenAI Images and OpenAI-compatible relays;
- ByteDance Seedream, Aliyun DashScope, xAI Grok Imagine and Zhipu GLM-Image;
- local ComfyUI;
- **keyless sign-in through existing ChatGPT, Grok or Google subscriptions**.

Support varies by feature. GIFs need OpenAI or a compatible relay; the ChatGPT-subscription channel can't output GIFs yet. Studio and comparison run on cloud providers only.

**Caution (wiki's note):** the subscription channels reuse a consumer account through the provider's endpoints. The README says to follow each provider's terms of service; check them before relying on this.

## Setup

- **Requirements:** a stable DSH release and Node.js ^22.19.0 or ≥ 24.0.0.
- **Install:** run `pnpm dsh plugin --profile web add dsh-image-gen@latest` (or install from the GitHub URL or a local clone), or simply ask the DSH agent to install it.
- **Configure:** open Plugins → dsh-image-gen, choose a provider, add a key or sign in, then **Test connection** or **Fetch models**.
- **Data:** keys and subscription tokens are kept in DSH Credentials. Prompts and reference images go to the chosen provider. Gallery records mirror to `~/.dsh/image-gen/gallery/`.

## See Also

- [DSH Game Studio](../ai-game-creation/dsh-game-studio.md): another DeepSeek Harness plugin (one-sentence games)
- [Anima](anima.md): a local anime image model you could run through the ComfyUI route
- [Open AI Canvas](open-ai-canvas.md)
- [Video Canvas](video-canvas.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [Six video plugins for DeepSeek Harness](deepseek-harness-video-plugins.md): VideoCut, Remotion, HyperFrames, Generative Media, Seedance Art, Video Use
- [DeepSeek Harness beyond coding: six plugins](../ai-coding-agents/dsh-six-non-coding-plugins.md): Windows control, Blender, decks, images, content ops, games
- [Qwen-Image-2.1](qwen-image-2-1.md): one 7B model for text-to-image, multi-reference editing and transparent RGBA images (non-commercial Qwen Research License)
- [Ming-Image-0.2-Design](ming-image.md): 6B MIT design model with exact text rendering, top open-weights model on Artificial Analysis; needs an 80 GiB GPU
- [Qwen-Image-3.5](qwen-image-3-5.md): Alibaba's hosted successor (API only): hundred-round stable editing, 10 references, RGBA output, from 0.08 yuan per image
