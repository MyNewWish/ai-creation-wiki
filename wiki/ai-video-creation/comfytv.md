# ComfyTV (jtydhr88): a TapNow/LibTV-style canvas and media workbench that runs inside ComfyUI

> Sources: jtydhr88, ComfyTV GitHub README and repository metadata, collected 2026-12-22; 动画大丸家 (WeChat), "开源版TapNow来了！无限画布，完全免费！", 2026-11-01
> Raw: [comfytv-readme-excerpt](../../raw/ai-video-creation/comfytv-readme-excerpt.md); [2026-11-01-comfytv-open-source-tapnow](../../raw/ai-video-creation/2026-11-01-comfytv-open-source-tapnow.md)
> Updated: 2026-12-24

## Overview

ComfyTV (jtydhr88/ComfyTV, **GPL-3.0**) is a **ComfyUI custom-node package** that turns ComfyUI into an infinite-canvas creation app in the style of TapNow and LibTV. It then goes further, into a full media workbench across image, video, audio, music, panorama, 2D layers and 3D. At collection it had 1217 stars. The WeChat article bills it as "an open-source TapNow".

The article's analogy:

- **ComfyUI is bricks.** You wire low-level nodes (load model, sample, save) into a workflow and run the whole thing.
- **ComfyTV nodes are prefabricated parts.** Each node hides a complete process, such as a video-generation node with LTX 2.3 or MiniMax H3 inside.

The two are layers, not rivals, and can be mixed:

- **Stay in ComfyUI** for fine sampler control or complex custom graphs.
- **Use ComfyTV** for trying shots again and again, stitching shots together, subtitles and light grading, without bouncing between generation and editing apps.

## Core ideas

- **Per-node Run.** Each stage runs on its own, outside ComfyUI's global queue. Downstream stages read a snapshot of upstream output, so re-running one shot doesn't re-run the chain.
- **Project-centric.** There is one canvas per project, and every output is kept with full history.
- **Your models, your workflows.**
  - Curated workflows run on your local models.
  - You can import any ComfyUI workflow as JSON and bind its inputs in a GUI.
  - Bridge nodes plug in other ComfyUI plugins, and remote ComfyUI machines can act as extra runners.
- **Built-in libraries.** Assets (images, video, audio, 3D), resources (LUTs, fonts, SoundFonts) and prompt fragments, all reachable with `@` in prompts. Optional **Eagle** integration archives renders with their full provenance.

## What's inside (~190 stages)

- **Image:** generate, edit, inpaint, outpaint, upscale, relight and multi-angle camera, plus SAM part splitting and line-art extraction.
- **2D layer editor and storyboard:** a real layered editor inside a node, with **PSD import and export**. The storyboard workbench adds onion skin and animatic, GIF or PDF export. The engine is the author's separate Pentrado project.
- **Video (~100 nodes):**
  - editing, colour (LUT, ASC CDL), keying, roto and tracking;
  - compositing with 39 blend modes and 57 transitions;
  - a large FX set and 360° tools;
  - single-pass **FX Chain**, scopes, and speech-to-text subtitles.
- **Audio (30+):** dynamics, EQ, loudness, denoise, convolution reverb (including your own room), and built-in **stem split**.
- **Music:** MusicXML scores, piano-roll and MIDI editors, and a SoundFont synth.
- **Panorama and 3D:** text or image to 360° panorama; a Scene3D stage with keyframed cameras; 3D generation, a geometry workshop and PBR materials.
- **Director console:** a shot-by-shot timeline where every clip is generated. It uses a **shared reference cast** for consistency across shots, and content-addressed caching so only changed clips re-render.

## Agents

All agent features are **off by default**:

- **ComfyTV Bot** is a chat panel beside the canvas. It drives your local **Claude Code, Codex or Qwen Code**, or an OpenAI-compatible endpoint. It builds nodes, runs them, looks at the results and iterates.
- **MCP server** at `/comfytv/mcp`, with **51 tools**. These include editing the native ComfyUI graph (`claude mcp add --transport http comfytv http://127.0.0.1:8188/comfytv/mcp`). It shares ComfyUI's trust boundary, so **don't expose port 8188 carelessly**.
- **Agent Skills.** One ships built in: `h3-cinematic-director`, for [MiniMax H3](minimax-h3.md) production.

## Install and caveats

- **Install:** clone into `ComfyUI/custom_nodes` and restart ComfyUI. With ComfyUI Desktop, macOS or several installs, clone by absolute path into the *running* instance, which its startup log names. Check that `__init__.py` is at the top level, then fully restart the backend.
- **It's a shell.** Generation nodes still need the matching local models; `docs/models.md` lists them. `docs/roadmap.md` marks which backend workflows are still TODO.
- **GPL-3.0** applies to the plugin. If you ship a modified version, its source must be released under GPL too.

## Related

- The same author also makes **ComfyArt**, a local design canvas the article calls an "open-source Lovart" (733 stars), and **ComfyReel**, another ComfyUI canvas.
- [OpenTV](opentv.md) is another open canvas studio pitched against LibTV and Higgsfield. It is a standalone app, whereas ComfyTV lives inside ComfyUI.
- [Video Canvas](video-canvas.md) and [Open AI Canvas](open-ai-canvas.md) are other canvas-style creation tools.
- [dsh-image-gen](dsh-image-gen.md) and [Anima](anima.md) also route work through local ComfyUI.

## See Also

- [OpenTV](opentv.md)
- [MiniMax H3](minimax-h3.md)
- [Video Canvas](video-canvas.md)
- [Open AI Canvas](open-ai-canvas.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [SparkDiffusion](sparkdiffusion.md): up to 265× faster Wan video via sparse attention + few-step distillation + FP8; SparkStreamer streams H3 video with stereo audio
