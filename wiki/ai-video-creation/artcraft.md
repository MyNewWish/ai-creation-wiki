# ArtCraft

> Sources: storytold / ArtCraft Team, ArtCraft GitHub README and repository metadata, collected 2026-12-10; 乐驿李先生 (WeChat), ArtCraft：17 款能交给 AI 操作的纯 Rust 开源软件，覆盖修图、剪辑、办公和 CAD, 2026-12-20
> Raw: [artcraft-readme](../../raw/ai-video-creation/artcraft-readme.md); [2026-12-20-artcraft-17-rust-crafting-apps-for-ai](../../raw/ai-video-creation/2026-12-20-artcraft-17-rust-crafting-apps-for-ai.md)
> Updated: 2026-12-21

## Overview

ArtCraft (storytold/artcraft, Rust, dual MIT / Apache-2.0) pitches itself as "The IDE for artists": a desktop app for interactive AI image and video creation. You compose in 2D, stage scenes in 3D and pick the models that fit, turning prompting into "crafting" with visual tools. It is the oldest and most-starred desktop app in this topic: 43446 stars as of collection; created 2022-03-31.

## Crafting features

- Image to Location (consistent environments for multiple shots)
- 3D and 2D image compositing
- Image to 3D Mesh
- Character Posing and Character Identity Transfer from a posed mannequin
- Scene Blocking with Kitbashing
- Background Removal
- Mixed Asset Crafting

Prompt-first tools: text to image, prompted and canvas (mask/inpaint) image editing, and image to video.

## Models and providers

- **Hosted ArtCraft provider:**
  - images: Nano Banana, GPT Image, FLUX, Seedream
  - video: Seedance, Kling, Veo, Sora, Vidu, MiniMax H3, Flux
  - music: Suno
  - 3D meshes: Hunyuan 3D, Tripo3D, Meshy, Rodin
  - worlds and Gaussian splats: Marble
- **Account-based providers:** Grok, Midjourney, Sora, and World Labs.
- **Planned:** Kling, Google, Runway and Luma integrations, plus support for existing OpenArt and Freepik subscriptions.

## The Crafting Apps: 17 native tools agents can drive (second source)

A WeChat article (乐驿李先生) covers a second product line from the same storytold organisation. It is a set of **17 Crafting Apps**, published on GitHub between late September and early November 2026. Each is written from scratch in Rust and replaces one professional desktop app. The article took its version and feature data from the official site and GitHub, as of 2026-12-20. It did not test the performance figures, which are vendor claims.

**What they share:**

- native Rust builds, with no Electron or WebView;
- local files and compute, with no cloud;
- builds for macOS, Windows and Linux, and FreeBSD in some cases;
- a dual MIT / Apache-2.0 licence, free;
- one installer, ArtCraft Launcher 0.21.0, for all 17 apps and their updates.

**Built for agents.** Every menu item, button, tool and dialog is a command. Each app exposes those commands through at least one of a `<app>-cli`, a line-delimited JSON control channel or an MCP server, and many expose all three. The article counts:

| App | Commands |
|---|---|
| FilmCraft | 650+ |
| PhotoCraft | 500+ |
| WordCraft | 422 |
| FigCraft | 400+ |
| Craft Anything | 320 tools, each both a CLI subcommand and an MCP tool |
| DeckCraft | 200+ |

There are two ways to drive them:

- **Headless engine for batches**, such as grading a folder of RAWs, converting `.docx` to PDF, or building assets in CI.
- **Attached to a running window**, which can also read UI state, click, drag, type and take screenshots. An agent can then read back the document or render it to check its own work.

Automation is **off by default**. In PdfCraft, for example:

- the MCP server runs over stdio only when an agent starts it;
- the desktop control channel listens only on loopback and needs a token;
- headless runs are fenced to folders with `--automation-read-root` and `--automation-write-root`.

**The apps:**

| App | Replaces | Version · status | Notable claims |
|---|---|---|---|
| PhotoCraft | Photoshop | 0.24.6 · Early alpha | PSD/PSB with layers; 134 of 135 test files round-trip byte-for-byte |
| VectorCraft | Illustrator | 0.26.0 | SVG/PDF; MCP lets agents draw in the app |
| LightCraft | Lightroom | 0.23.0 | pure-Rust RAW decoder; ~4 ms per slider drag on 24 MP |
| PdfCraft | Acrobat | 0.23.2 · Early alpha | no crash across a 983-file corpus |
| DesignCraft | InDesign | 0.23.0 | Knuth-Plass line breaking; print PDF |
| FigCraft | Figma | 0.21.0 · Early alpha | Dev Mode emits CSS/HTML/React/SwiftUI/Compose; self-hosted collaboration |
| FilmCraft | Premiere Pro | 0.21.1 | own codecs without FFmpeg (H.264, HEVC, ProRes, VP9) |
| EffectCraft | After Effects | 0.26.0 | 259 effects; JS expressions; Lottie |
| AniCraft | Animate | 0.3.0 · Early alpha | opens .fla/.xfl; sprite sheets, Lottie |
| TextureCraft | Substance 3D Painter | 0.7.4 | GPU bake ~12× CPU; glTF/FBX/USD; UDIM |
| MaterialCraft | Substance 3D Designer | 0.5.0 | node materials that tile seamlessly; sends `.mcmat` to TextureCraft |
| SoundCraft | Pro Tools | 0.21.0 | only CLAP plugins listed |
| WordCraft | Word | 0.21.0 | native .docx |
| DeckCraft | PowerPoint | 0.20.0 | .pptx, Morph |
| GridCraft | Excel | 0.20.0 | 500+ functions incl. LAMBDA; pivot tables |
| CADCraft | AutoCAD | 0.22.1 | DXF R12–2018; opens DWG |
| Craft Anything | none | 0.7.0 · Early alpha | inspects sites, apps, games and files, then rebuilds them with a coding agent; clean-room option; actions outside your rules go to you for review |

**Stars** as of 2026-12-20 (per article): PhotoCraft 85,219 and Craft Anything 54,203. PdfCraft and FilmCraft each have over 20,000.

**Status.** Five apps are Early alpha and twelve are In development. None is marked stable. The article's advice:

- try them on non-critical work first;
- test format compatibility with your own files, such as PSD smart objects, `.docx` comments, CAD blocks and PDF forms;
- don't expect the old plugin ecosystems to carry over.

**For game and video creators,** the relevant apps are TextureCraft, MaterialCraft, EffectCraft, AniCraft and FilmCraft. An agent can drive them headless to batch-produce textures, motion graphics or edits. Craft Anything's inspect-then-rebuild approach can also be pointed at games.

## Pricing for the generation studio (second source)

ArtCraft Studio, the image and video generator described above, is open source and free, but model calls cost credits. The pricing page on 2026-12-20 showed a 20% discount for paying annually:

| Plan | Per month with discount | Per year | List price per month |
|---|---|---|---|
| Basic | 8 美元 | 96 | 10 |
| Pro | 28 美元 | 336 | 35 |
| Max | 48 美元 | 576 | 60 |
| Enterprise | custom | | |

You can use it without a subscription by bringing your own compute or third-party subscriptions. Failed generations refund their credits.

The article's thesis: building commands, state and permissions for agents, while keeping a human in control, will become a basic software requirement, like performance. It argues this matters more than adding a chat box.

## Downloads

Windows, macOS and Linux builds (AppImage, DEB, RPM, Arch, Flatpak), or build from source.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [Nomi](nomi.md)
