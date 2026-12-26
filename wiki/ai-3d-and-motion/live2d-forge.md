# Live2D Forge: one anime illustration → a layered, rigged, relightable WebGPU avatar

> Sources: pengx17/live2d-forge README and repository metadata, collected 2026-12-26; 程序杂记4216 (WeChat), "单图变Live2D！纯WebGPU开源", 2026-12-25
> Raw: [live2d-forge-readme](../../raw/ai-3d-and-motion/live2d-forge-readme.md); [2026-12-25-live2d-forge-single-image-to-live2d](../../raw/ai-3d-and-motion/2026-12-25-live2d-forge-single-image-to-live2d.md)
> Updated: 2026-12-26

## Overview

Live2D Forge (pengx17/live2d-forge, **MIT**) turns **a single character illustration** (PNG or JPG) into an interactive Live2D-style avatar. The pipeline splits the image into about 49 layers, rigs 21 bones and compiles everything into one open **K2D2** file, which plays in the browser on **pure WebGPU**. Done by hand, splitting a PSD and outsourcing the rig takes one to two weeks.

**Status at collection:** 708 stars, 73 forks, created 2026-12-02, last push 2026-12-24. There's a live demo with the original character Celeste at live2d-forge.pages.dev. The project is not affiliated with Live2D Inc. and includes no Cubism SDK code.

## The design: an agent skill plus six deterministic commands

The author's early version was nearly 9万 lines of hard-coded logic and broke on every new image. They deleted 6.5万 lines. What's left is a short `SKILL.md` for the agent, which does the judgement work: writing the blueprint, semantic decomposition and blind visual review. Six CLI commands, written in the Pion language, do the mechanical work:

| Command | Job |
|---|---|
| `prep` | normalise background and framing |
| `gen` | generate native-alpha layers (NanoBanana 3 via the Gemini API) |
| `cut` | mask surgery, eyes, mouth, and `restore` to lock visible areas back to the original |
| `pack` | compile layers into a K2D2 bundle: harmonic skin weights, a mouth grid, baked surface maps |
| `verify` | 7 hard checks (framing, geometry, contacts, privacy, structure, rig_head, pixels) |
| `site` | sync, serve and deploy the WebGPU stage |

**A new character needs a new blueprint, not new code.** The blueprint is a frozen `layer_ir.json` that keeps draw order, generation references and skeletal attachment as separate entries. Failed checks loop back to the blueprint, and visual defects loop back to generation. This is a clean example of the pattern where the skill does the judgement and scripts do the work, as also seen in [Spine AI Generator](spine-ai-generator.md).

## Keeping the original art intact

- **AI only paints what's hidden.** Face passes see only the original art. `cut restore` locks every visible pixel back to the original along a distance field, so brushwork isn't regenerated.
- **Isolated repair for hidden layers.** When the back hair was generated with the portrait still in its references, it copied the front bangs (correlation 0.9450). Leaving the portrait out of the references and adding structural hints dropped that to 0.0288. The lesson: keep the original out of the references for layers it covers.
- **Detailed eyes and mouth.** Each eye has 8 layers (sclera, iris, pupil and a lagging catchlight) for spherical refraction. The mouth uses a 21-cell mouth-shape grid, so speaking doesn't stretch the cheeks.

## Motion and light without 3D models

- **Skinning and physics.** Skin weights come from solving Δw=0 (harmonic coordinates). The 21 bones use spring-damper physics, and hair is 4-node chains that swing in an S-wave and settle after one rebound.
- **Relighting from 2D.** `pack --bake-surface` inflates the layer silhouettes into normal and ambient-occlusion maps and extracts hair-flow fields, all offline. The stage can then relight the character for window light, lanterns and several art styles while keeping the painted skin tones.
- **Inputs.** Webcam face tracking (MediaPipe, in-browser), the phone gyroscope, and Gemini TTS or Live voice for lip-sync.

## Limits

- **Anime art only.** Semi-realistic support was withdrawn.
- **WebGPU only,** with no WebGL fallback.
- **Motion range.** Deep side views and big arm waves are still limited.
- **Not for Cubism or VTube Studio.** The output is open **K2D2, not `.moc3`**, so it won't load in those tools.
- **Requirements.** You need the Pion toolchain and a **Gemini API key**, because layer generation and voice are paid API calls.
- **Licence check.** One optional offline tool uses Talking Head Anime 4 weights, which are **CC BY-NC 4.0, non-commercial**. Leave it out if the avatar will be used commercially.

## Where it fits

- **Compared with LangCore.** [LangCore Live2D Studio](langcore-live2d-studio.md) also aims at layered avatars.
- **Other 2D rigging.** [Rigby2D](rigby2d.md) and [Spine AI Generator](spine-ai-generator.md) cover 2D rigging for game sprites. Live2D Forge targets a single relightable portrait for a website mascot, a VTuber-style stage or an AI voice character.

## See Also

- [LangCore Live2D Studio](langcore-live2d-studio.md)
- [Rigby2D](rigby2d.md)
- [Spine AI Generator](spine-ai-generator.md)
- [Mesh Avatar Studio](mesh-avatar-studio.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
