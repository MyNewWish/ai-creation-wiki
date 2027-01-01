# Ashen: a code-only 3D film engine your AI writes and your PC renders (plus a Live2D character hack)

> Sources: nkieswetter/ashen-engine GitHub README and metadata, collected 2026-12-31; 大鱼读书 (WeChat), "AI自写3D引擎：12秒出片接上Live2D", 2026-12-19 (the author's own Python + ModernGL prototype, made before Ashen's source release)
> Raw: [2026-12-19-ashen-code-only-3d-engine-plus-live2d](../../raw/ai-3d-and-motion/2026-12-19-ashen-code-only-3d-engine-plus-live2d.md)
> Updated: 2027-01-01

## Overview

**Ashen** (nkieswetter/ashen-engine, 277 stars at collection, first release candidate out) is a **free 3D filmmaking engine for Windows**: *you direct the shot, your AI writes the code, your PC renders the film.* Its creator, Nick, has directed film and commercials for 30 years and isn't a programmer. They were struggling with AI-written Three.js and Blender scripts when the AI suggested building a minimal renderer from scratch in **Python and ModernGL**.

**The idea:** traditional 3D pipelines were designed for people clicking, not for models writing code. AI-written Blender scenes run to thousands of lines and break whenever the API changes. Ashen instead describes the whole world as **compact procedural code and GLSL shaders**, with no external model files and no path tracing.

- **Fast, on modest hardware.** The official site reports a film of nearly three minutes rendered in 14 minutes, against the 20+ hours the creator would budget in Blender. Another demo ran in under seven minutes on a laptop's **Intel UHD integrated graphics**, offline and with no credits.
- **Locked coordinates.** Change the rain, light, wind or camera and every building stays exactly where it was. Video models, by contrast, redraw the whole shot on each retry. Or, as the article puts it, video models draw blind boxes while code 3D builds a set.
- **The limit, in the creator's words:** scenes, architecture and objects work now; **shots with real people don't**.

## Getting started

1. **Hand it to your agent.** Give a trusted local assistant the repo link and your idea. With your permission it reads `README.md` and `ONBOARDING.md`. It explains each wait, and asks before downloading, installing, checking graphics or rendering a full film.
2. **Pick a starter.**
   - **Through the arch:** an 8-second Full HD flight over a bridge into a burning city. It needs the Core and Bridge kits.
   - **A quicker sunset:** a 5-second shot that needs Core alone.
3. **Check the requirements.** Windows x64, 64-bit Python 3.14, and compatible graphics (built-in GPUs can work). Allow 1 GB for Core, or 5 GB for both kits.
4. **Verify the downloads.** Compare each ZIP's SHA-256 against the owner's independent fingerprints. No account is needed, and once set up it runs offline.

**Licences:** the original code and guides are Apache-2.0, and the named pictures and textures are CC BY 4.0. Terrain data and dependencies keep their own terms; see `WHAT_CAN_I_DO.md` in each download.

## Adding characters: one creator's prototype

Before Ashen's source came out, a WeChat author rebuilt the approach in Python + ModernGL on an Apple M4. The figures below are **for that prototype, not Ashen**:
- **The scene:** a harbour with over 60,000 triangles and thirteen 1K normal maps, **all generated in code**, rendered at 720p and 351 fps.
- **Changing it:** four stills in different weather and camera states took under half a second.
- **The character:** a 2D swordswoman added with [LangCore Live2D Studio](langcore-live2d-studio.md)'s Physics3 pendulum chains and FFD deformation. Three tricks make her sit in the 3D world:
  1. **Same camera.** Her feet and head are projected with the 3D camera matrix, so she scales and moves with the set; foot sliding measured 0.0 px.
  2. **Same wind.** The wind value that moves the sea and the bell also moves her hair and clothes, while her feet stay locked to the ground.
  3. **Relit per scene.** Warm backlight at sunset, cool blue in the storm, a lantern side-light, a contact shadow and a foreground rain layer.
- **The result:** a 12-second 720p clip rendered in 11.4 seconds.

## When to use it

- **Good for:** architecture, harbours, city nights, sci-fi devices and product demos, with stylised 2D or Live2D characters on top.
- **Not for:** complex creatures, detailed faces or realistic cloth.
- **Video models are still the tool for photoreal people.** Ashen is the place to build a set you can re-shoot deterministically, at no cost per take.

## See Also

- [LangCore Live2D Studio](langcore-live2d-studio.md)
- [cpp-3d-styles](../ai-video-creation/cpp-3d-styles.md): C++ code-made 3D film styles
- [Five free tools that save video-model credits](../ai-video-creation/five-free-tools-without-video-models.md): cpp-motion-guide previz and claymation
- [mcp-for-blender](mcp-for-blender.md)
- [AI Motion Studio](../ai-video-creation/ai-motion-studio.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [raea](../ai-video-creation/raea.md): agent-written TypeScript scenes rendered on your GPU for videos, ad versions, 3D and games; FSL licence (no competing products)
