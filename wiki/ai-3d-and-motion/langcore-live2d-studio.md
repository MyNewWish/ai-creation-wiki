# LangCore Live2D Studio: one character sheet → 47 layers → a face-tracked Live2D-style avatar, with no Cubism SDK

> Sources: Misakago, langcore-live2d-studio GitHub README (English) and repository metadata, collected 2026-12-22; 终将Ai行 (WeChat), "不到两天冲上2000 Star！AI把一张角色图拆成47层，做出会动的虚拟人", 2026-12-11
> Raw: [langcore-live2d-studio-readme-excerpt](../../raw/ai-3d-and-motion/langcore-live2d-studio-readme-excerpt.md); [2026-12-11-langcore-live2d-47-layers-from-one-sheet](../../raw/ai-3d-and-motion/2026-12-11-langcore-live2d-47-layers-from-one-sheet.md)
> Updated: 2026-12-31

## Overview

LangCore Live2D Studio (Misakago/langcore-live2d-studio) turns **one anime character sheet into a rigged, physics-driven 2.5D avatar** that follows your face through a webcam. It runs in the browser, on desktop or phone.

Normally that means a Live2D artist cutting the character into dozens of parts by hand, then rigging them in Cubism. Here the cutting is done by **Nano Banana 3**, and the rig runs on the project's **own WebGL2 engine**, with no closed Cubism SDK.

It went viral fast: about 2000 stars two days after its 2026-12-09 creation, and 3892 at collection. The README credits it with #1 in JavaScript on GitHub Trending on Dec 10–11.

**Security warning from the README:** a third-party `LangCore-Live2D-Studio-x64.7z` / `.exe` "installer" circulating online was not made by the project and is suspected malware. Get it only from the official repo, its Releases or its listed sites. Compare [agent-skill supply-chain attacks](../ai-coding-agents/agent-skill-supply-chain-attacks.md).

## How it works

1. **Split the sheet into layers.** Start from a front-facing full-body image. Nano Banana 3 splits it in four passes: body, then face and hair in parallel, then eyes. You check problem areas (hair roots, shoulders, neck, lashes) in a comparison image, then add mouth shapes, closed eyes and clothing layers. The sample character ends up as **47 pixel-aligned RGBA layers**:
   - **7 per eye:** sclera, iris, two highlights, a star overlay, lashes, crease, and a closed "happy" lid;
   - **6 for the mouth**, AIUEO plus VBridger shapes;
   - layered hair, clothing, ribbons and glow.
2. **Deform them in WebGL2.** The engine, `banana-live2d-player`, uses 4×4 cubic Bézier surface deformation, Bézier path deformation and Body → Neck → Head kinematics. Head turns bend the face, hair and features instead of rotating a flat picture.
3. **Add physics.** Coupled spring-pendulum chains swing the bangs, hair, ahoge, cat ears, skirt and ribbons with inertia. There are **12 chains** per the README; the article counted 10.
4. **Track your face locally.**
   - MediaPipe Face Landmarker gives **52 ARKit-style face signals**, smoothed by a One-Euro filter. Microphone lip-sync is also supported.
   - The model is bundled offline.
   - **Privacy Mode is on by default**: it shows face landmarks instead of your camera image.

**Extras:**

- a layer inspector (zoom 50%–500%, single-layer PNG download);
- a transparent **desktop-pet** overlay on Windows, available in local dev;
- a UI in five languages;
- MP4 "SAR card" exports.

## Agent skill and packages

- **`nb3-live2d-studio` skill.** It is a 6-phase orchestrator for Antigravity, Claude Code, Cursor and similar agents. It covers the layer split and Nano Banana 3 prompts, the WebGL2 rig and physics, UI and tracking, then packaging, Playwright visual QA and Cloudflare deployment. Copy it into your project, hand your agent a character sheet, and ask it to follow the skill.
- **Run and deploy.** `pnpm install` and `pnpm run dev` start it. A build is a self-contained static bundle with no CDN, deployable to Cloudflare Workers.
- **Packages from any GitHub repo (`?pkg=owner/repo`).** These load characters, accessories, expression or motion packs, and sandboxed iframe widgets client-side. Script widgets never auto-run from a URL and need your approval.
- **Community workshop.** 45 creator works were listed at collection, including community rigs of 42, 48 and 87 layers.

**It is not one-click.** The source art, the quality of the AI split and your manual tuning all decide the result.

## Licences

- **Code is AGPL-3.0-only.** Distributing a build, or serving a modified version over a network, obliges you to publish the source.
- **The sample character art, its split layers and demo assets are CC BY-NC-ND 4.0:** personal study and non-commercial demos only, no derivatives. Gallery characters carry their own licences.
- **For commercial use, bring your own art** and check its rights.

## Related

- **[Five open-source digital humans](../ai-video-creation/open-source-digital-humans.md):** AIRI and Open-LLM-VTuber *display* Live2D avatars. LangCore is about *building* one from a single image.
- **[GNM](gnm.md):** a parametric 3D head with expression blendshapes, which is the 3D route to a face-driven character.
- **[Humanoit](humanoit.md):** a full 3D character editor in the browser.
- **[ComfyTV](../ai-video-creation/comfytv.md):** its author also maintains ComfyUI-See-through, which splits an anime illustration into 2.5D layers for Live2D workflows.

## See Also

- [Five open-source digital humans](../ai-video-creation/open-source-digital-humans.md)
- [GNM](gnm.md)
- [Humanoit](humanoit.md)
- [Anima](../ai-video-creation/anima.md): anime image model for making the source character sheet (non-commercial weights)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Photo → 3D parallax Live Photo](photo-to-3d-parallax-live-photo.md): local matting + FLUX fill + Depth Anything 3, rendered in OpenGL or 3DGS
- [Rigby2D](rigby2d.md): open-source 2D skeletal animation editor (Spine alternative) with AutoRig and an optional MCP server
- [Spine AI Generator](spine-ai-generator.md): one illustration → split parts, inpainted occlusions, bones and weights → Spine assets
- [Mesh Avatar Studio](mesh-avatar-studio.md): one illustration → agent-rigged 2D mesh avatar you stream as through OBS
- [Live2D Forge](live2d-forge.md): single anime illustration → 49 layers, 21-bone rig, relightable K2D2 avatar on pure WebGPU (MIT)
- [Ashen](ashen-engine.md): free code-only 3D film engine for Windows (Python + ModernGL, procedural scenes and shaders, runs on integrated graphics); no realistic people yet
