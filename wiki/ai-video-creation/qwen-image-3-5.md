# Qwen-Image-3.5: Alibaba's hosted image model for hundred-round edits, 10 references and transparent output

> Sources: WeChat image post "逆天生图神器来了！阿里千问Qwen-Image-3.5", 2027-01-01
> Raw: [2027-01-01-qwen-image-3-5-api-release](../../raw/ai-video-creation/2027-01-01-qwen-image-3-5-api-release.md)
> Updated: 2027-01-01

## Overview

**Qwen-Image-3.5** is Alibaba's (ATH multimodal lab) newest image model, released December 30. It does text-to-image, image-to-image and **multi-turn editing**. Unlike [the earlier open Qwen-Image](qwen-image-2-1.md), it appears to be **API-only**: no Qwen-Image-3 weights were on Hugging Face at collection.

## What's new

- **Edits that don't drift.** Over a hundred rounds of continuous editing, text, faces and background details are kept. The post calls this the dividing line from most rivals.
- **Up to 10 reference images** per request, combining people, products, props and scenes in one picture.
- **Native RGBA transparency**, plus extracting a subject from a real photo. That means no separate cut-out step.
- **Text in dozens of languages**, with up to 10 mixed in one image.

## Rankings and price

- **Arena single-image editing:** 1481 points, second worldwide and first among Chinese models. It is also the top Chinese model on Arena's multi-image editing and text-to-image boards.
- **API price:** from 0.08 yuan per image, which the post puts at about a third of comparable overseas models. A 2K image costs 20% less than on 3.0 and 68% less than on 3.0-Pro.
- More reference images cost more, so try a small batch before scaling up.

## When to use it

- **Ads and e-commerce:** change copy and backgrounds repeatedly without redrawing.
- **Storyboards:** the same character across outfits and scenes.
- **Game and poster assets:** transparent sprites and elements straight out.
- **Localisation:** mixed-language text in one image.

**Choosing between the Qwen models:**
- Use 3.5 when you want a paid, hosted model that survives long edit chains.
- Use [the earlier Qwen-Image](qwen-image-2-1.md) if you need **local weights**, bearing in mind its research-only licence.
- [Ming-Image](ming-image.md) is the MIT open-weights option for precise text.

## See Also

- [Qwen-Image (earlier open release)](qwen-image-2-1.md)
- [Ming-Image](ming-image.md)
- [dsh-image-gen](dsh-image-gen.md)
- [Agent Sprite Forge](../ai-3d-and-motion/agent-sprite-forge.md)
- [OpenDirector](opendirector.md)
