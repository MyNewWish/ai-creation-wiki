# Mesh Avatar Studio: one illustration → an agent-built 2D mesh avatar you can stream as (VTuber, OBS)

> Sources: shinshin86, mesh-avatar-studio GitHub README and repository metadata, collected 2026-12-24; 开源先驱 (WeChat), "免费开源，一张图长出虚拟形象会眨眼、能直播", 2026-10-23
> Raw: [mesh-avatar-studio-readme](../../raw/ai-3d-and-motion/mesh-avatar-studio-readme.md); [2026-10-23-mesh-avatar-studio-one-image-vtuber](../../raw/ai-3d-and-motion/2026-10-23-mesh-avatar-studio-one-image-vtuber.md)
> Updated: 2026-12-26

## Overview

Mesh Avatar Studio (shinshin86/mesh-avatar-studio, **MIT**) turns **one illustration into an animated 2D mesh avatar**: it blinks, talks, turns its head, breathes and sways its hair. The division of labour:
- **A coding agent** (Claude Code or Codex) reads the image, places the rig, cuts it into layers and reviews the result in fixed poses.
- **You** fine-tune it in a local web editor by dragging control points.
- **Then you go live:** the avatar follows your face and voice from a webcam and microphone, and streams into OBS.

**Status at collection:** 2768 stars, up from 537 in its first five days per the WeChat post. Created 2026-10-04, last push 2026-12-20. It needs Node.js 22.17+. The WeChat post calls it an **IKEA flat pack**: the AI assembles the hard half, and you do the rest.

## The four steps

1. **The agent builds it.** In the repo folder, ask Claude Code or Codex to create an avatar from your PNG, following `docs/agent-guide.md`. The agent:
   - checks how accurately it reads coordinates;
   - places the rig on zoomed grids;
   - cuts the image into layers;
   - renders a motion review in fixed poses.

   Best input is a **front-facing, head-and-shoulders PNG with a transparent background**.
   - **One-command route:** with the Codex CLI, `npm run create -- image.png`. It can also generate a random anime character with `--random`.
2. **Check it** in the editor: run a pose test (head turn, tilt, eye close) and try lip sync with kana text.
3. **Fix by dragging.** Select a part and move its dots; the preview updates live. Outline changes trigger a quick layer rebuild.
4. **Drawn eyes and mouths.** Without drawings, blinking and talking are pure mesh deformation. Codex can **draw closed eyes, vowel mouths and expressions** with OpenAI image generation. That sends the image and masks to OpenAI, so it asks first, and `--no-variants` keeps everything local. Claude Code can't generate images itself, so it prepares the masks and prompts for another image generator.

## Live, streaming and sharing

- **Live page:**
  - webcam face tracking with calibration;
  - microphone lip sync;
  - 8 expressions on keys 1–8, which a Stream Deck can trigger;
  - optional light-following shading with presets;
  - experimental upper-body tracking.
- **Privacy:** camera video and microphone audio **stay on your machine**. Only numeric motion values reach the stream view.
- **OBS:** add the stream view as a Browser Source, for example 1080 × 1080, with a transparent background. OBS's Virtual Camera brings the avatar into Zoom or Meet.
- **Player without install:** a browser-only page at shinshin86.github.io runs tracking, lip sync and expressions on a `.mavatar` file, with nothing uploaded.
- **Sharing:** a `.mavatar` file bundles the rig, layers, expressions and optionally the source image. You can also export a PNG, a ZIP of all eight expressions, or a WebM.
- **Experimental native runtime:** Rust, including a transparent macOS desktop avatar.

## Limits

- **Not an app.** You run Node.js and the command line; uv, Python and Playwright are needed for agent builds.
- **Image quality decides the result.** Side faces or busy backgrounds often fail, per the post.
- **Natural expressions cost money.** Natural blinks and speech need image-generation credits for the drawn variants.
- **Windows:** folder-permission issues can arise when an agent's sandbox creates the project.

## Where it fits

| | Mesh Avatar Studio | [Rigby2D](rigby2d.md) | [Spine AI Generator](spine-ai-generator.md) | [LangCore Live2D Studio](langcore-live2d-studio.md) |
|---|---|---|---|---|
| Goal | live VTuber avatar | game and film animation | Spine assets for engines | Live2D-style anime rig |
| Who rigs | coding agent, then you | you (AutoRig from layered art) or agent via MCP | automatic (vision model) | AI layer split |
| Output | `.mavatar`, OBS stream | JSON/.skel for 9 runtimes, video | Spine JSON/.spine | 2.5D rig |
| Licence | MIT | MIT/Apache | Apache-2.0 | AGPL (art CC BY-NC-ND) |

For full **3D** characters, see [Humanoit](humanoit.md). For the dialogue side of a talking avatar, see [Five open-source digital humans](../ai-video-creation/open-source-digital-humans.md).

## See Also

- [Rigby2D](rigby2d.md)
- [Spine AI Generator](spine-ai-generator.md)
- [LangCore Live2D Studio](langcore-live2d-studio.md)
- [Five open-source digital humans](../ai-video-creation/open-source-digital-humans.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [talkinghead](../ai-video-creation/talkinghead.md): one photo + speech → lip-synced talking video; 169 MB Ditto student, real time on a 4 GB laptop GPU
- [YI Pose Reference](yi-pose-reference-library.md): 4385 faceless pose images plus copyable pose descriptions for AI image generation
- [Live2D Forge](live2d-forge.md): single anime illustration → 49 layers, 21-bone rig, relightable K2D2 avatar on pure WebGPU (MIT)
