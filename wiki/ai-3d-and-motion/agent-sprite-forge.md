# Agent Sprite Forge: agent skills that turn one request into 2D sprites, maps and browser-playable games

> Sources: 0x0funky/agent-sprite-forge GitHub README and repository metadata, collected 2026-12-27; 开源开箱 (WeChat), "AI一句话造2D游戏素材", 2026-12-26; WeChat image post "ASF：让AI用一张角色图，做出整套游戏素材", 2026-12-31
> Raw: [agent-sprite-forge-readme](../../raw/ai-3d-and-motion/agent-sprite-forge-readme.md); [2026-12-26-agent-sprite-forge-one-line-2d-assets](../../raw/ai-3d-and-motion/2026-12-26-agent-sprite-forge-one-line-2d-assets.md); [2026-12-31-asf-one-character-image-full-asset-set](../../raw/ai-3d-and-motion/2026-12-31-asf-one-character-image-full-asset-set.md)
> Updated: 2026-12-31

## Overview

**Agent Sprite Forge (ASF)** (0x0funky/agent-sprite-forge, MIT; 8771 stars on 2026-12-27, 15667 by 2026-12-31) is a set of agent skills for Claude Code, Codex, Grok and Antigravity. It tackles the usual first blocker in a small 2D game: a character needs several move sets, aligned, sliced and packed. From one request it makes:

- **A whole move set from one still.** You approve a master picture; idle, walk, run, attack, jump and hurt follow. HD or pixel art.
- **Moves from words.** The image model designs key drawings and the in-betweens, with no video clip and no skeleton.
- **Objects that turn, take light and break.** One painting becomes 32 sides and a heap of pieces.
- **Eight-direction** figures for top-down maps.
- **True 1x pixel sprites** on one grid, in the look of a picture you like.
- **Maps** with collision for Tiled, Godot 4 and LDtk, plus icons, props and effects.
- **Playable games (v1.0).** HD-2D boss battles, side-scrollers with depth, and living maps with wind, water and lamps. Each one is **a single HTML file**.

ASF has **no house style**. It shows a few takes and lets you pick.

## Three skills, three ways to animate

The main production skills, which you can call by name:
- **`$generate2dsprite`** makes characters, action frames, props and effects.
- **`$video2dsprite`** turns a video into character animation.
- **`$generate2dmap`** makes maps, scenes and playable prototypes.

There are three ways to get the motion:
1. **Draw it.** The image model paints the key frames and the in-betweens.
2. **Extract it.** Frames are pulled from a motion video.
3. **Redraw from a video.** A motion video is used only as reference, and the frames are repainted as pixel art in one consistent style.

Scripts also check for **duplicate frames**. Leave **hand grips and facial details** for you to confirm by eye.

**A good first prompt:** ask it to design a 2D pixel character from scratch, show you the concept art first, then (after you confirm) make idle and walk animations with a GIF preview.

## Which AI does what

The README says one AI subscription is enough and no API key is needed. The agent paints through the Codex, Grok or Antigravity CLI you're signed in to. **Claude Code directs well but can't paint**, so it needs one of those beside it. The README timed the same flying-side-kick move on different set-ups (one run each, not a ranking):

| Set-up | Result |
|---|---|
| Codex alone | 6 pictures, 13 minutes |
| Grok alone (its video model drives the motion) | 3 clips, 22 minutes |
| Claude Code + Codex | 12 pictures, 101 minutes |
| Claude Code + Codex + Grok (their pick) | 13 pictures and 2 clips, 65 minutes |
| Antigravity | 2 pictures, 23 minutes, then its picture allowance ran out |

## How it works

1. **You ask.** The agent fills gaps and plans size, view and motion.
2. **Your AI draws.** You approve the first picture before anything is built on it.
3. **Tools measure and mend** the background, pixel grid, size, colours, timing and sliding feet. Only bad drawings are repainted.
4. **Export.** PNG frames and sheets with timing, Aseprite, Godot 4, WebM/MP4, Tiled/LDtk, or one HTML page.

**Install.** In Claude Code it's a plugin (`claude plugin install agent-sprite-forge@agent-sprite-forge`). For Codex, Grok or Antigravity, run `tools/install_skills.py`. Both need numpy, Pillow and scipy. Clips need ffmpeg 5.1 or newer, and HD-2D battles and side-scrollers need Blender 4.2 or newer.

## Caveats

- **"No API cost" really means your own subscription.** The WeChat review notes that image and video routes still cost money, and you need two routes configured.
- **Tested narrowly.** Playable pages are web pages, not engine projects. They were tried only in Chrome and Edge on one Windows PC (the review says an RTX 4090).
- **Check hands and faces yourself.** The tools can't judge them.
- **The licence covers ASF, not its output.** Generated images follow the image provider's terms, and the README warns against tracing or prompting for characters or people you don't have rights to. The optional pixel-effects route uses [PixelFX](../ai-game-creation/pixelfx.md), which you clone separately. Keep each render's `CREDITS.txt`.

## See Also

- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [PixelFX](../ai-game-creation/pixelfx.md)
- [Pixel-art games with AI](../ai-game-creation/pixel-art-games-with-ai.md)
- [NB3 pixel character craft](../ai-game-creation/nb3-pixel-character-craft.md)
- [15 open-source projects for making a game alone](../ai-game-creation/solo-game-dev-15-open-source-projects.md)
- [Qwen-Image](../ai-video-creation/qwen-image-2-1.md): open image model with native transparent (RGBA) output, non-commercial licence
- [Pixel Grove](../ai-game-creation/pixel-grove.md): 44,000 CC0 animated pixel sprites drawn purely in JavaScript (8,800 subjects × 5 styles), with an llms.txt index for agents
