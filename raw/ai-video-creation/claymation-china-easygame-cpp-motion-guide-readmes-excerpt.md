# claymation, china, EasyGame and cpp-motion-guide — README excerpts

> Source: https://github.com/fournarin/claymation ; https://github.com/zahT3/china ; https://github.com/paipiange2/easygame ; https://github.com/cth9191/cpp-motion-guide (README.md files; cpp-motion-guide BENCHMARK.md)
> Collected: 2026-12-31
> Published: repositories created 2026-12-11, 2026-12-04, 2026-12-26 and 2026-12-13

> **Note:** Excerpts, not snapshots: the READMEs are long or carry mixed licences (china's film is CC BY-NC 4.0 and its docs CC BY 4.0). GitHub metadata at collection: fournarin/claymation 2145 stars, MIT; zahT3/china 694 stars, MIT (code); paipiange2/easygame 545 stars, MIT; cth9191/cpp-motion-guide 546 stars, MIT.

## claymation (fournarin)

- A clay kit for three.js plus a skill that teaches a coding agent to use it: describe a scene and the agent sculpts, lights and animates it at twelve poses a second and renders the video; every shape is made in code.
- Good for launch loops, page heroes, greetings, title letters and small games. Install: `npx skills add fournarin/claymation`; works in Claude Code, Codex, Cursor and others; needs Node 22.20 or newer and ffmpeg.
- The agent looks at stills of its own work and fixes what's off; on an M1 Max each still takes about half a second. In published test runs a scene took an agent 3 to 21 minutes, misses included.
- Without an agent: a browser playground, or `npm install claymation three@0.162.0`. MIT licence.

## china (zahT3)

- A 24-second film with 36 shots, each containing an arc whose peak sits on the same line at 50.5% of frame height, all hard cuts. Made by directing Claude Code from 2026-11-27 to 2026-12-02 (versions V5 to V9.15). As of 2026-12-05 the original had 97.7万 plays and the making-of 40万.
- The author only judged: said what they wanted, scored candidates, watched cuts, approved every spend, listened to the score, signed off. Claude Code measured references, wrote prompts and code, called generators, rendered, composited and logged.
- Shots: 14 Seedance video, 11 stills (Seedream, GPT Image), 10 code-made animations, 1 Blender render. `lock.py` measures the arc in each plate so the renderer frames its peak at 50.5%. Score: Lyria solo instruments and hits arranged to the beat by `audio/score_v11.py`.
- Generation cost: visuals about ¥210 (estimated), Lyria $2.24. Replication via AGENTS.md (the agent quotes before each spend and stops where a human must look or listen) costs about ¥100.6 plus $0.32, excluding GPT Image; needs Python 3.11, ffmpeg, Blender 5.1.2 and Volcano Ark and OpenRouter keys. Original generated assets are not included, so a rerun will differ.
- general-workflow.md: ten steps for making a short film with a coding agent, with rules to copy into your own AGENTS.md.
- Licences: code MIT; the film and its contact sheet CC BY-NC 4.0; prompts, docs and diagrams CC BY 4.0.

## EasyGame (paipiange2, formerly ai-minigame-publisher)

- A skill plus local visual workbench (http://127.0.0.1:4173) that lets an AI agent publish an AI mini-game to 18 platforms in one go or by selection; renamed from ai-minigame-publisher at v2.2.0.
- Workbench: pick from 36 built-in templates or pull all 400+ OpenGame templates; rename, convert cover.webp to cover.png, play-test; tick platforms, log in by QR code or key, package and upload a preview, then confirm before formal submission.
- Tiers: A — 8 platforms by official CLI/API (Douyin mini-site, Douyin interest card, Bilibili Toy, TapTap Maker, TapTap Play, Roblox Build, Meta Horizon, itch.io via butler); B — 7 with auto compliance ZIP plus browser upload (Xiaohongshu, YouTube Playables, Google Playground, CrazyGames, WeChat mini-games, Telegram Mini App, 233 乐园); C — 3 cloud workbench hand-off packages (Tencent 游点灵, NetEase 星匣, Unity Spark).
- Detects H5, Canvas 2D, Three.js, Douyin projects, Roblox .rbxl, Meta .apk, Godot, Cocos and Laya; installs missing official CLIs with consent; preview upload plus a second confirmation gate, never silent publishing.
- Optional AI assistant (DeepSeek, SiliconFlow, Qwen, Doubao, OpenAI, OpenRouter or local Ollama) to translate, restyle or adjust difficulty.
- Install by `irm ... install.ps1 | iex` or `curl -fsSL ... install.sh | bash`, or clone and run the script offline; installs to ~/.agents/skills/easygame and ~/.claude/skills/easygame.

## cpp-motion-guide (cth9191)

- Test camera moves and cuts before spending AI video credits: write a scene with a coding assistant and render a silent 1080p MP4 on Mac (Metal, CPU fallback) or Windows (Direct3D 11). Give the video model the MP4 for timing and stills for the look. Runs locally with no API key, subscription or credits. Two scenes: alpine (5 seconds) and starter (4 seconds).
- Benchmark (BENCHMARK.md, Windows 11, RTX 5090, one 25-second 12-shot brief, same model in Codex): C++ with the installed renderer 10m 16s total, 51 requests, estimated $6.07; Three.js with HyperFrames 14m 27s, $9.45; Blender with EEVEE 16m 30s, $12.86. C++ took 29% less time and 36% lower estimated cost than Three.js. Median export from finished source: 14.8 seconds C++, 23.8 seconds Three.js, 109.0 seconds Blender. The renderer was prebuilt from an earlier project; no equally customised Three.js starter was tested.
