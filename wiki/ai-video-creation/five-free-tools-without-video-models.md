# Five free tools that save video-model credits: claymation, china, EasyGame, cpp-motion-guide, LocAvatar

> Sources: NEOVIEW (WeChat), "不用视频模型也能做动画了：5个免费工具，画一笔黏土就动起来", 2026-12-30; GitHub READMEs and metadata of the four repos below, collected 2026-12-31
> Raw: [2026-12-30-five-free-tools-without-video-models](../../raw/ai-video-creation/2026-12-30-five-free-tools-without-video-models.md); [claymation-china-easygame-cpp-motion-guide-readmes-excerpt](../../raw/ai-video-creation/claymation-china-easygame-cpp-motion-guide-readmes-excerpt.md)
> Updated: 2027-01-01

## Overview

Video-model credits are the biggest cost in short video. Each failed take costs money. A WeChat roundup picked five free open-source tools that **avoid video models where they can**, or spend credits only once the shot is planned:

| Tool | What it does | Licence | Stars at collection |
|---|---|---|---|
| **claymation** | an agent sculpts and animates clay stop-motion in three.js code | MIT | 2145 |
| **china** | the full open process behind a viral 24-second promo film | code MIT, film CC BY-NC | 694 |
| **EasyGame** | publish an AI mini-game to 18 platforms from one workbench | MIT | 545 |
| **cpp-motion-guide** | rehearse camera moves and cuts in C++ before paying for video | MIT | 546 |
| **[LocAvatar](locavatar.md)** | real-time local AI avatar on your own GPU | see its page | 753 |

All but LocAvatar need a computer, and the interfaces are in English. The author suggests starting with claymation.

## claymation: clay stop-motion with no video model

- **What it is:** a clay kit for three.js plus a skill that teaches your agent to use it. Describe a scene, such as a clay cat asleep on a windowsill in the rain as a 6 second loop. The agent sculpts it in code, lights it, animates it **twelve poses a second** like real stop-motion, and renders the video.
- **It checks its own work.** The agent looks at stills of what it made and fixes problems. In published test runs, misses included, a scene took **3 to 21 minutes**.
- **Good for:** launch loops, page heroes, greetings, title lettering and small games.
- **Install:** `npx skills add fournarin/claymation`. It needs Node 22.20+ and ffmpeg.
- **No agent?** There's a browser playground, or the npm package.

## china: how a viral promo film was made with an agent

A 24-second film with **36 shots**. Each shot contains an arc whose peak sits on the same line, at 50.5% of the frame height, and the shots are joined by hard cuts. It had 97.7万 plays by early December.

**The split of work:** the author only judged. They said what they wanted, scored candidates, approved every spend and signed off. Claude Code measured the references, wrote the prompts and code, called the generators, rendered and composited.

**The shots:**
- 14 Seedance video clips;
- 11 stills from Seedream and GPT Image;
- 10 code-made animations;
- 1 Blender render.

**Holding the composition:** a script, `lock.py`, measures the arc in each base image so the renderer can frame its peak at the same height.

**Cost:** about ¥210 for visuals (the author's estimate) plus $2.24 for Lyria music. Replicating it via `AGENTS.md` costs about ¥100.6 plus $0.32, excluding GPT Image. The agent quotes before each spend.

**Licences:** the code is MIT, the docs and prompts CC BY, and **the film itself CC BY-NC**, so you can't reuse it commercially. Its ten-step `general-workflow.md` is the reusable part.

## EasyGame: one workbench, 18 publishing platforms

EasyGame (formerly ai-minigame-publisher; the article says 17 platforms, the README now says 18) is a skill plus a **local web workbench** for publishing AI-made mini-games.

1. Pick one of 36 built-in templates, or pull the 400+ OpenGame templates. Or open your own game.
2. Rename it, convert the cover image, and play-test.
3. Tick the platforms, log in by QR code or API key, and upload a preview. **Confirm before formal submission**; it never publishes silently.

| Tier | Platforms | How |
|---|---|---|
| A (8) | Douyin mini-site and interest card, Bilibili Toy, TapTap Maker and Play, Roblox Build, Meta Horizon, itch.io | official CLI or API |
| B (7) | Xiaohongshu, YouTube Playables, Google Playground, CrazyGames, WeChat mini-games, Telegram Mini App, 233 乐园 | compliance ZIP, then browser upload |
| C (3) | Tencent 游点灵, NetEase 星匣, Unity Spark | hand-off package for their cloud workbenches |

**What it detects:** H5, Canvas, Three.js, Godot, Cocos, Laya, Roblox and Meta projects.

**AI is optional.** You can connect DeepSeek, Qwen, OpenAI or local Ollama to translate a game, restyle it or change its difficulty.

**Security:** the quick install pipes a remote script into your shell (`curl … | bash` or `irm … | iex`). Prefer cloning and reading `install.sh` first, since it also logs in to your publishing accounts.

## cpp-motion-guide: plan the shot before paying for it

Write a scene with a coding assistant and render a **silent 1080p MP4 locally**: on a Mac with Metal (falling back to CPU), or on Windows with Direct3D 11. There's no API key, subscription or credits. Then give the video model the MP4 for timing and stills for the look.

**The author's benchmark:** a 25-second, 12-shot brief on Windows with an RTX 5090, using the same model in Codex.

| Workflow | Total time | Estimated API cost |
|---|---|---|
| C++ with the prebuilt renderer | 10m 16s | $6.07 |
| Three.js with HyperFrames | 14m 27s | $9.45 |
| Blender with EEVEE | 16m 30s | $12.86 |

The C++ renderer already existed from an earlier project, and no equally tuned Three.js starter was tested. Treat this as the author's setup, not a general result.

## Where to start

- **Short clips with no budget:** claymation.
- **Planning a paid AI video:** cpp-motion-guide, then the video model, with china as a model of the human-judges, agent-builds split.
- **Publishing an AI mini-game widely:** EasyGame, alongside [Releasing on Steam](../game-design-cases/steam-direct-release-gates.md) and [Web-game monetization platforms](../game-design-cases/web-game-monetization-platforms.md).

## See Also

- [LocAvatar](locavatar.md)
- [cpp-3d-styles](cpp-3d-styles.md): 630 3D animation styles for C++ film-making
- [lemo-animi](lemo-animi.md): stop-motion shorts from one sentence
- [AI Motion Studio](ai-motion-studio.md)
- [Four platforms for solo AI games](../game-design-cases/four-platforms-for-solo-ai-games.md)
- [Web-game monetization platforms](../game-design-cases/web-game-monetization-platforms.md)
- [Ashen](../ai-3d-and-motion/ashen-engine.md): free code-only 3D film engine for Windows (Python + ModernGL, procedural scenes and shaders, runs on integrated graphics); no realistic people yet
- [raea](raea.md): agent-written TypeScript scenes rendered on your GPU for videos, ad versions, 3D and games; FSL licence (no competing products)
