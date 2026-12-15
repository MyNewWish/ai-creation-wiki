# 开源一人游戏工作室三选一：4.2 万星绑引擎，25 个模板直接改

> Source: https://mp.weixin.qq.com/s/FZ3d_9hbQwPea3kYGD-jlw (WeChat 公众号，文 / AI愚人众)
> Collected: 2026-12-11
> Published: 2026-12-05

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English, plus a few short quotes. Read the original at the source link above.

## Scope

A side-by-side pick of three open-source projects that all call themselves a "one-person game studio" (一人游戏工作室). The author did not re-run the tools; stars, template counts and agent counts were re-checked via the GitHub API on 2026-12-05.

Stars on 2026-12-05: Claude-Code-Game-Studios 42027, OpenGame 5460, OhMyGame 5331.

## Axis 1: engine or not (decides what you can export)

- **Claude-Code-Game-Studios** assumes an engine. First step is picking Godot 4, Unity, Unreal 5 or Web in `project.yaml`; code root follows the engine (Godot `src/`, Unity `Assets/`, Unreal `Source/`). The README marks three engine routes "Not yet shown" — scaffolded but not tested to the same level.
- **OhMyGame** defaults to web games (Phaser, Three.js, React Three Fiber). Engines come via plugins: Godot, Unity, Unreal, Blender, Aseprite, Tiled, plus WeChat and Douyin mini-game platforms. In the author's earlier hands-on, installing an engine plugin meant cloning the plugin repo first (~5 minutes stuck there); the engine itself must still be installed by you.
- **OpenGame** is engine-free. All 25 built-in templates in its README are HTML5/Three.js projects; the "Unity & Unreal" slogan means turning your coding agent into a full-stack game studio, not exporting Unity projects.

## Axis 2: code or not (decides where you work)

- **OhMyGame**: code stays in the background. You chat and arrange assets on a canvas; the agent drafts a design doc, writes code, opens a live preview and plays it. Earlier hands-on run: 540 seconds, 36 items, 143-line `index.html`, zero dependencies, no step needed an editor.
- **OpenGame**: middle ground. A template remix gives a draft with full source (`index.html`, `logic.js`, design docs). 12 game-specific MCP tools, 18 engineering handbooks, automated QA (static logic checks, three-layer numeric simulation, headless Chromium playtest).
- **Claude-Code-Game-Studios**: code all the way. 49 agents, 75 workflow skills, 15 hooks inside Claude Code; fixed collaboration protocol (agent asks, offers 2–4 options, you decide, drafts reviewed before writing). README comparison cited: the same requirement built as four games at different rigour levels; the version that wrote 30 documents up front ranked last with two blind reviewers plus one human playtest, so the default tier is the lightest.

## Shortest path and one hard limit

- **OhMyGame** — install the macOS (Apple Silicon) or Windows build, connect a model or a locally signed-in Claude Code / Codex / OpenCode; no bundled model, 40+ providers with your own key, no per-use fee. Limit: automated playtesting is open-loop (plan a batch of inputs, run, then inspect) — it catches unresponsive clicks but doesn't replace a human playthrough. No installer for Intel Mac or Linux; source build needs Bun 1.4.5+ and Node 22.19+.
- **OpenGame** — needs Git, Git LFS, npm, Node 22.18+; install the entry skill with Skills CLI, connect local Studio and the 12 `openmotion_game_*` MCP tools, remix a template, publish from the Publish panel once QA is green. Limit: releases API returned 0 releases; repo created 2026-11-25; README admits it's early. WeChat mini-game: auto-packaging plus a three-step wizard and QR preview upload; Douyin and QQ mini-games use guided DevTools flows. Licensing, software copyright registration and review remain your job.
- **Claude-Code-Game-Studios** — clone into an empty folder, open Claude Code at the project root (where `CLAUDE.md` and `project.yaml` are), have Git, Python 3 and Bash (Git for Windows' Bash on Windows, else hooks silently skip), run `/prototype` first. Limit: must start at the root; starting in a subdirectory like `src/` skips hooks and path rules. On 2026-12-05: 96 open issues, last push 2026-11-09.

## How to choose (paraphrased)

- Want something playable fast, no code, assets and game in one window → OhMyGame.
- Targeting WeChat/Douyin mini-games, fine starting from a template, want packaging-to-upload automated → OpenGame.
- Already a daily Claude Code user building a long-lived engine project → Claude-Code-Game-Studios.

Outputs differ: OhMyGame publishes a browser link plus community (login required); Claude-Code-Game-Studios doesn't handle publishing — you export from your engine.

Star growth (heat, not completeness): Claude-Code-Game-Studios ~36297 (2026-11-07) → 42027; OpenGame 3115 (2026-11-29, per a third-party X post) → 5460; OhMyGame 2055 (2026-11-11) → 5331.

## Short quotes

- "星数是热度不是完成度。"
- "涨得快不等于跑得通"

## Links given in the article

- https://ohmygame.ai/
- https://github.com/nexu-io/opengame
- https://github.com/Donchitos/Claude-Code-Game-Studios
