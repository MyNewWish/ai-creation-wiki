# 做 AI 视频的，这 15 个 GitHub 仓库真是挖到宝了！99 种电影风格、244 种特效703 条提示词，全部免费

> Source: https://mp.weixin.qq.com/s/mS9MTecunw_ZPFdkk0p-aw (WeChat article by 明见如是)
> Collected: 2026-12-14
> Published: 2026-11-21

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English, plus 1 short quote. Read the original at the source link above.

## Framing

15 repos ordered by the stages of making one film, from understanding a reference to shipping. Install only the stage you're stuck on. Stars were checked by the author, keep changing, and are a reference only.

## Repos by stage (stars as given)

1. Understand
   - **Rea-Video** (11k+): splits an mp4 shot by shot, labels shots live-action / AI-generated / code-rendered, infers cameras, light, props. Outputs `report.html` for people and a layered `VIDEO.md` agents read per layer to save tokens. Needs ffmpeg, Python 3.10+.
2. Style and prompts
   - **Lemo-Opuscar** (18k+): 99 film styles in 15 groups, each a code-built short plus `STYLE.md`; after one install, one line shoots your subject in a style. Its author says it works well with Claude models at high effort; others may not reproduce it.
   - **Awesome Opus 5.5 Videos** (1.6k+): 700+ prompts (703) for code-made videos, each with the original author's text.
3. Code as camera
   - **Remotion** (70k+): video in React; reuse a title component across thirty videos; data-driven animation.
   - **HyperFrames** (80k+, HeyGen): agent writes HTML/CSS, rendered to MP4; shortest path for demos, UI motion, dashboards. "写 HTML，渲视频，为 Agent 而生".
   - **Remotion Skills** (7k+): official agent rules on Remotion patterns that break; `npx remotion skills add`; author says rework drops noticeably.
4. Effects and 3D
   - **EffectCraft** (8.9k): Rust compositor; layers, keyframes, 300+ effects, 3D camera/lights; native macOS/Windows/Linux and browser. Calls itself young; 1000+ open issues.
   - **PixelFX** (8.3k): 244 pixel-art effects as code; character effects are move sets (charge, release, contact freeze, recovery) that chain into combos and export as sprite sheets.
   - **Three.js** (110k+): browser 3D. **GSAP** (30k+): web animation, now fully free.
   - **Blender MCP** (30k+): community, not official. Install needs pip, the Blender add-on, then starting the MCP server and registering it in the client; skip one and it won't connect.
   - **ComfyUI** (140k+): node-based diffusion front end for footage, background swaps, frame interpolation.
5. Remove the AI look (author: the stage most worth installing)
   - **Unslop** (18k+): finds purple gradients, glowing borders, emoji icons, shouty copy, uneven spacing, then iterates; Next.js/React/Vue/Svelte/Tailwind, or just a live URL.
   - **Impeccable** (110k+): verbs polish/bolder/critique/audit plus 62 hard rules, no model calls or key. Unslop edits; Impeccable gives vocabulary and checks.
   - **Anthropic Skills** (190k+): official repo most of these skills derive from.

## Caveats

Setup (ffmpeg, Python 3.10, Node, Blender, ComfyUI; GPU for local models) is the real cost; code renders can take hours; prompt-library videos belong to others, so check licences before commercial use.

## Links

JuneYaooo/rea-video, lemomo-ai/lemo-opuscar, storytold/effectcraft, patch-gg/pixelfx, yihui-dev/awesome-opus5-5-videos, heygen-com/hyperframes, remotion-dev/remotion, remotion-dev/skills, ahujasid/mcp-for-blender, mrdoob/three.js, greensock/GSAP, Comfy-Org/ComfyUI, heydamir/unslop, pbakaus/impeccable, anthropics/skills (all on https://github.com/).
