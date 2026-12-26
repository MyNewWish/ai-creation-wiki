# Spine AI Generator: one 2D illustration → separated parts, bones, weights and Spine assets

> Sources: funsanity, Spine-AI-Generator GitHub README (English) and repository metadata, collected 2026-12-24
> Raw: [spine-ai-generator-readme](../../raw/ai-3d-and-motion/spine-ai-generator-readme.md)
> Updated: 2026-12-26

## Overview

Spine AI Generator (funsanity/Spine-AI-Generator, **Apache-2.0**) is a local Node.js web tool that does the tedious first stretch of 2D skeletal animation automatically.
- **Input:** one character illustration.
- **What it does:**
  1. A **Claude vision model** works out which parts exist and what covers what.
  2. It cuts each part out at pixel level and **inpaints the regions hidden behind other parts**.
  3. It infers a bone hierarchy, pivots, meshes and seam weights.
  4. It adds an idle animation.
- **Output:** Spine assets for Cocos, Unity (spine-unity), LayaAir, Phaser, PixiJS or Spine 4.0–4.2, plus a `.spine` project if the Spine editor is installed.

**Status at collection:** 271 stars, created 2026-09-20, last push 2026-11-03.

The README is explicit that this is **not one-click finished animation**. The output is a clean, editable starting point (parts separated, hierarchy built, weights painted) for an artist to finish.

## Pipeline

```mermaid
flowchart TD
    I[Illustration PNG + structure prompt] --> S0["0 · Scene understanding<br/>Claude vision → part table:<br/>bbox, pivot, parent, depth, polygon"]
    S0 --> S1["1 · Cutout<br/>MobileSAM / SAM 3, or polygon fallback<br/>exclusive pixel ownership by depth"]
    S1 --> S2["2 · Occlusion inpainting (optional)<br/>image model redraws the whole part,<br/>keep its pixels only where hidden"]
    S2 -->|"score fails"| S2
    S2 --> S3["3 · Skeleton<br/>bones from occlusion, grid mesh,<br/>≤ 4 bones per vertex, slots by depth"]
    S3 --> S4["4 · Idle animation + export<br/>Cocos / Unity / LayaAir / Phaser / PixiJS / Spine 4.0–4.2<br/>+ .spine via official Spine CLI"]
```

Each stage has its own **quality gate** and retries rather than passing bad output downstream:
- **Stage 0:** truncated JSON is retried with a bigger token budget.
- **Stage 2:** inpainting is scored on colour error, coverage and leftover magenta guide stripes, and redrawn if it fails.
- **Stage 4:** export errors out if the Spine CLI rejects the file.

Details worth borrowing:
- **Hierarchy comes from occlusion.** The thing on top is the child: the covered part is the parent and draws first.
- **Pixel ownership is exclusive.** Overlapping pixels go to the highest-depth part, and each mask is clamped inside its own box, so a small accessory can't erase a big part.
- **Inpainting by stencil.** The hidden area is marked with magenta stripes on a white canvas, the model draws the *whole* part, and only the hidden pixels are kept. A full-image `_base_plate` layer covers hairline seams, and guards replace near-white, near-black or mid-dark "botched" fills.
- **A seamless idle.** The whole character stretches ~1.3% vertically, anchored at the soles, with one shared transform so seams never open. Only the head sways, by 0.6°.
- **Version handling.** Spine 3.8 uses `angle` where 4.0+ uses `value`, and skins are an object in 3.8 but an array in 4.x.
- **No home-made `.spine` writer.** The format is private and changes between patch versions, so the tool goes through the official CLI rather than risk silent corruption.

## Requirements

| Feature | Requires | Without it |
|---|---|---|
| Part analysis | **Anthropic API key** (or a gateway via `ANTHROPIC_BASE_URL`) | does not work |
| Cutout, skeleton, export | **Node 20+** | does not work |
| Pixel-exact masks | MobileSAM, about 800 MB of Python, optional | coarser polygon masks |
| Hidden-region fill | an image-generation model, optional | covered areas stay transparent |
| `.spine` project | Spine 4.x installed, optional | engine assets still export |

Run `npm install`, set the key, then `npm run web` and open http://localhost:3000. Analysis, inpainting and segmentation call models over the network; cutting, assembly, skeleton building and export are local.

## Prompting: describe structure, not the picture

The quality of the part table depends on the prompt. A good prompt lists the parts, says what each rotates around, and gives the draw order. "An angry woman" is the README's bad example. There are four templates, editable in `config/prompt-templates.json`:

| Template | Split strategy | Parts |
|---|---|---|
| Character | body as root, clothing inside-out; **merge each hand with its held prop** (splitting them guarantees a gap) | 6–15 |
| Prop | split only by real motion (wheel, trigger), pivot on the true axis | 4–10 |
| Effect | layers by distance from the core, pivots at the centre | 3–8 |
| Item | split only what moves | 1–5 |

Shared rules: pad bounding boxes 3–5 px, because over-framing by 5 px beats under-framing by 1 px, and put pivots at the real joint, not the part's centre.

**Limits:** it works best on art with clear part boundaries and unambiguous overlaps. Heavily interleaved parts or lots of semi-transparency need manual cleanup.

## Where it fits

- **[Rigby2D](rigby2d.md)** opens Spine exports with a migration checker, and the WeChat post on Rigby2D says the account's earlier Spine AI tools feed into it. The likely path is Spine AI Generator for the automatic split and rig, then Rigby2D (or Spine) for animation and game runtimes. Rigby2D's own AutoRig, by contrast, needs art that already comes in layers.
- **[LangCore Live2D Studio](langcore-live2d-studio.md)** solves the same splitting problem for Live2D-style anime sheets with Nano Banana layers. Spine AI Generator targets game-engine Spine assets.

## See Also

- [Rigby2D](rigby2d.md)
- [LangCore Live2D Studio](langcore-live2d-studio.md)
- [Photo → 3D parallax Live Photo](photo-to-3d-parallax-live-photo.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Mesh Avatar Studio](mesh-avatar-studio.md): one illustration → agent-rigged 2D mesh avatar you stream as through OBS
- [Live2D Forge](live2d-forge.md): single anime illustration → 49 layers, 21-bone rig, relightable K2D2 avatar on pure WebGPU (MIT)
- [nb3-pixel-character-craft](../ai-game-creation/nb3-pixel-character-craft.md): Nano Banana 3 skill for pixel sprite sheets on CC0 IK mannequins
