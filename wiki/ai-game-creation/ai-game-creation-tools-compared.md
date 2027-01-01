# AI game creation tools compared

> Sources: GitHub READMEs and repository metadata of Game-Anything, OhMyGame, OpenGame and nine agent game-dev skill/bridge repos, all collected 2026-12-10; AI愚人众 (WeChat), "开源一人游戏工作室三选一", 2026-12-05; AI愚人众 (WeChat), AnfoGame, 2026-12-11; 游侠精灵 (WeChat), 2026-12-16; 游侠精灵 (WeChat) on Unity Spark, 2026-12-17; 小塔 - 次元塔 (WeChat) on Roblox Build, 2026-12-16; EchoVerse 回响宇宙 on tibo.dog and pstack, 2026-12-18
> Raw: [game-anything-readme](../../raw/ai-game-creation/game-anything-readme.md); [ohmygame-readme](../../raw/ai-game-creation/ohmygame-readme.md); [opengame-readme](../../raw/ai-game-creation/opengame-readme.md); [claude-code-game-studios-readme](../../raw/ai-game-creation/claude-code-game-studios-readme.md); [awesome-gamedev-agent-skills-readme](../../raw/ai-game-creation/awesome-gamedev-agent-skills-readme.md); [godogen-readme](../../raw/ai-game-creation/godogen-readme.md); [threejs-game-skills-readme](../../raw/ai-game-creation/threejs-game-skills-readme.md); [dsh-game-studio-readme](../../raw/ai-game-creation/dsh-game-studio-readme.md); [godot-ai-readme](../../raw/ai-game-creation/godot-ai-readme.md); [unreal-engine-skills-for-claude-code-readme](../../raw/ai-game-creation/unreal-engine-skills-for-claude-code-readme.md); [pixelfx-readme](../../raw/ai-game-creation/pixelfx-readme.md); [universal-modder-readme](../../raw/ai-game-creation/universal-modder-readme.md); [ai-yuren-three-way-pick](../../raw/ai-game-creation/2026-12-05-open-source-one-person-game-studio-three-way-pick.md); [ai-yuren-anfogame](../../raw/ai-game-creation/2026-12-11-anfogame-godot-ai-workbench-chat-left-play-right.md); [2026-10-19-sac-little-prince-ai-3d-game-production-guide](../../raw/ai-game-creation/2026-10-19-sac-little-prince-ai-3d-game-production-guide.md); [2026-12-16-kidult-games-six-ai-agents-unity-mobile-games](../../raw/ai-game-creation/2026-12-16-kidult-games-six-ai-agents-unity-mobile-games.md); [2026-12-17-unity-spark-internal-ai-game-jam-winners](../../raw/ai-game-creation/2026-12-17-unity-spark-internal-ai-game-jam-winners.md); [2026-12-16-roblox-build-one-million-games-a-day](../../raw/ai-game-creation/2026-12-16-roblox-build-one-million-games-a-day.md); [2026-12-18-poteto-tibo-dog-four-days-pstack](../../raw/ai-game-creation/2026-12-18-poteto-tibo-dog-four-days-pstack.md); [opengamekit-readme](../../raw/ai-game-creation/opengamekit-readme.md)
> Updated: 2027-01-01

## Overview

Three open-source projects, all created in 2026, take the same basic approach: use the coding agent you already have (Claude Code, Codex and others) as the game developer, and add skills, a CLI or MCP tools, templates, and automated playtesting around it. They differ in goal:
- **Game-Anything:** learning games plus RL environments.
- **OhMyGame:** an all-in-one desktop studio with an asset canvas.
- **OpenGame:** template remixing plus mini-game and playable-ad distribution.

## Side by side

| | Game-Anything | OhMyGame | OpenGame |
|---|---|---|---|
| Repo | HKUDS/Game-Anything | WhiteTowerAI/ohmygame | nexu-io/opengame |
| License | MIT | Apache-2.0 | Apache-2.0 |
| Primary goal | Turn a topic into a learning game; games double as agent training environments | A one-person game studio: design, art, code, playtest, publish | Remix and re-style templates, verify, then publish or monetise |
| Form factor | Skills + `ga` CLI installed into a coding workspace | Desktop app (macOS Apple silicon, Windows x64); also exposes MCP | Skill + local stdio MCP server + Game Studio web app |
| Agent integration | One installer for 10 tools, including Codex, Claude Code, Gemini CLI, Cursor, OpenCode, DeepSeek Harness | Runs on Claude Code, Codex or OpenCode, or 40+ model providers with your own keys | Claims 22 local agents, including Claude Code, Codex, Pi, Cursor, Aider |
| Starting point | Genre templates + style packs | Prompt; web games (Phaser, Three.js, React Three Fiber) recommended | 25 built-in playable templates |
| QA | `ga verify` with six checks, including rule fidelity (`groundTruth`) and agent training (`mastery`) | Agent plays the game in a live preview and tries fixes | Validate, 3-tier balance simulation, headless Chromium playtest |
| Distribution | GameHub (submit by PR), AGX arenas | Publish to a link and the ohmygame.ai Community, multiplayer included | 9 game platforms (WeChat/Douyin/QQ mini games, TapTap, itch.io…) + playable ads for 9 networks |
| Unique angle | RL API (`reset`/`step`), baseline policies, learning outcomes | Multimodal asset canvas, plugins for Godot/Unity/Unreal/Blender | Monetisation pipeline, auto trailers and covers |

## Choosing

- **For teaching, or for training and evaluating agents**, use Game-Anything. It is the only one of the three with a training API and checks that the domain's rules actually decide outcomes.
- **For a GUI studio with asset generation in one place**, use OhMyGame. Its plugins reach into traditional engines (Godot, Unity, Unreal).
- **For shipping casual or mini-games and playable ads quickly**, use OpenGame. Its README markets more than its documented scope (see [OpenGame](opengame.md)).
- All three need only a local agent or your own API keys, with no per-run credits: they bring your own agent (BYOA) and your own key (BYOK).

## A second view: OhMyGame vs OpenGame vs Claude Code Game Studios

A WeChat article by AI愚人众 (published 2026-12-05) compares the three projects that all bill themselves as a "one-person game studio". It re-checked the numbers through the GitHub API on 12-05. It sorts them on two axes:
- **Engine or not.** This decides what you can export.
- **Code or not.** This decides where you work.

| | OhMyGame | OpenGame | Claude Code Game Studios |
|---|---|---|---|
| Stars on 12-05 | 5331 | 5460 | 42027 |
| Engine | Web games by default; engines through plugins (you still install the engine yourself) | None: all 25 templates are HTML5/Three.js projects | Engine is the premise: pick Godot 4, Unity, Unreal 5 or Web in `project.yaml` |
| Code | Hidden: chat and canvas, no editor needed | Middle: remix a template, tweak parameters or reskin, full source in the project | All code, inside Claude Code sessions |
| Exit | Browser link plus community; publishing needs a login | Packaging and upload to mini-game platforms | No publishing: you export from your engine |
| Hard limit | Auto-playtest is open-loop; no installer for Intel Mac or Linux | No release yet; repo created 11-25 | Must start Claude Code at the project root; 96 open issues, last push 11-09 |

Its recommendation:
- **Something playable first, without touching code:** OhMyGame.
- **WeChat or Douyin mini-games, starting from a template, with packaging and upload automated:** OpenGame.
- **Already a daily Claude Code user with a long-term engine project:** Claude Code Game Studios.

The article warns that stars measure heat, not completeness. All three grew in Nov–Dec 2026: Claude Code Game Studios from about 36297 (11-07) to 42027, OpenGame from 3115 (11-29) to 5460, OhMyGame from 2055 (11-11) to 5331. The README-based star counts elsewhere in this wiki were collected later (2026-12-10) and are higher.

## The wider agent game-dev toolchain

A second batch of repos fills in the rest of the studio around the coding agent. Stars are GitHub's as of collection.

| Layer | Tool | What it adds | Licence | Stars |
|---|---|---|---|---|
| Studio template | [Claude Code Game Studios](claude-code-game-studios.md) | `/prototype` brief → browser game → grow; studio mode with 49 agents | MIT | 42854 |
| Skill pack | [Awesome GameDev Agent Skills](awesome-gamedev-agent-skills.md) | 79 skills + router across 12 engines | Apache-2.0 | 14357 |
| Skill pack | [Godogen](godogen.md) | Two skills: engine-guide and asset-gen; deliberately no planning | MIT | 7619 |
| Skill pack | [Three.js Game Skills](threejs-game-skills.md) | Ten skills led by `threejs-game-director`, VFX kit, QA | MIT | 3633 |
| Plugin + sidebar | [DSH Game Studio](dsh-game-studio.md) | One-sentence 2D/3D games, playtests, WeChat Mini Game export | MIT | 1208 |
| Engine bridge | [Godot AI](godot-ai.md) | MCP into a live Godot editor | MIT | 4026 |
| Workbench | [AnfoGame](anfogame.md) | Windows desktop app: chat on the left, the real Godot game embedded on the right; bundles Godot AI + Cline SDK (star count from a 2026-12-10 article, not collection) | MIT | 1 |
| Engine bridge | [Unreal Engine Skills for Claude Code](unreal-engine-skills-for-claude-code.md) | Epic's official MCP plugin for the Unreal Editor | MIT | 2140 |
| Effects | [pixelfx](pixelfx.md) | 244 code-only pixel effects + a skill to make more | MIT | 12188 |
| Assets | [OpenGameKit](opengamekit.md) | 223 seeded presets across effects, retro SFX, auto-tiles and rigged sprites; exports to Godot/Tiled; 7 skills, CLI, MCP | MIT | 69 |
| Modding | [Universal Modder](universal-modder.md) | Agent mods PC games you own | MIT | 10143 |

Recurring traits:
- **Agent-agnostic skills.** Most install through `npx skills add`, using the `SKILL.md` format shared by Claude Code, Codex and Antigravity.
- **Headless playtesting.** Claude Code Game Studios, DSH Game Studio and Three.js Game Skills use headless browser checks as their verification step.
- **Ask before spending.** Paid asset generation needs a budget or an approval first (Godogen, DSH Game Studio).
- **Bridges warn about security.** The engine bridges are powerful: Epic's README warns that localhost is not a trust boundary.

3D assets and character motion for these pipelines are covered in [AI 3D and motion tools compared](../ai-3d-and-motion/ai-3d-and-motion-tools-compared.md).

The traditional-engine route works without any of these studios. In [Sac's Little Prince workflow](sac-little-prince-ai-3d-game-workflow.md), Tripo generates the assets, Blender, Auto-Rig Pro and Mixamo handle rigging and motion, and coding agents assemble the game in Unity. Agents drive Unity through its official Unity CLI and Pipeline package, which has an optional MCP mode. The old MCP server embedded in `com.unity.ai.assistant` is deprecated.

A hand-built alternative is [Kidult Games' six-agent workflow](kidult-games-six-agent-unity-workflow.md). It splits the work across six roles: a Haiku leader, two Opus designers, and Sonnet programmer, UI and reviewer agents. The programmer works through Unity MCP. Cards stop at two human locks, `SPEC_READY` and `REVIEW_READY`, and the reviewer cannot edit code.

Unity also has its own hosted chat-to-game tool, [Unity Spark](unity-spark.md). In Unity's internal contest, one winner had a mobile game's core running in about 10 minutes, then spent another 10 to 12 hours polishing it. Spark is in a region-limited closed beta, is not open in mainland China, and its projects cannot yet be moved into the Unity Editor.

Roblox ships the same idea to players at platform scale with [Roblox Build](roblox-build.md). One prompt yields a 2D/2.5D game in about four minutes, and over 75% of early users had never used Roblox Studio. After the US launch, players created over 1 million games in one day, but most went unplayed.

## See Also

- [tibo.dog and pstack](tibo-dog-pstack.md): a Vampire Survivors-like web game built in four days by agents gated on lint rules, TLA+ and a 124 KB budget

- [Game-Anything](game-anything.md)
- [OhMyGame](ohmygame.md)
- [OpenGame](opengame.md)
- [AnfoGame](anfogame.md)
- [Sac's Little Prince AI 3D game workflow](sac-little-prince-ai-3d-game-workflow.md)
- [Kidult Games' six-agent Unity workflow](kidult-games-six-agent-unity-workflow.md)
- [Unity Spark](unity-spark.md)
- [Roblox Build](roblox-build.md)
- [Cocos Engine](../game-engines/cocos-engine.md)
- [AI 3D and motion tools compared](../ai-3d-and-motion/ai-3d-and-motion-tools-compared.md)
- [AI video creation tools compared](../ai-video-creation/ai-video-creation-tools-compared.md), the same bring-your-own-agent/MCP pattern applied to video
- [AAAWorld](aaaworld.md): benchmark for one-prompt game generation, with human ratings
- [TJ Codely in Unity: 《豆豆 Dusty》](tj-codely-dusty-unity.md): Unity 中国 agent; design doc to itch.io demo; four-part change briefs
- [20 free repos for making a game alone](solo-game-dev-20-free-repos.md): engines, assets, play-testing and agent layers; install three first (Phaser/Three.js + Rapier + pixelfx/ACE-Step)
- [OpenGameKit](opengamekit.md): local pixel effects, sounds, tiles and sprites for agents
