# 79个游戏skill帮你开发微信小游戏

> Source: https://mp.weixin.qq.com/s/oRkvi3SLk19ZU6KtSy1v5Q (WeChat article by 一人AI作坊)
> Collected: 2026-12-14
> Published: 2026-12-14

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English, plus 2 short quotes. Read the original at the source link above.

## Project

- https://github.com/gamedev-skills/awesome-gamedev-agent-skills — about 14K stars; "一百七十万次安装" (about 1.7 million installs).
- 79 skills; you describe the task in plain words, it detects the engine from project files and picks the skills.
- Agent Skills format: works in Claude Code, Cursor, Windsurf, Cline, Codex, Gemini CLI, GitHub Copilot.
- Catalogue site: gamedev-skills.github.io/awesome-gamedev-agent-skills.
- Free, Apache-2.0; README, eval results and every skill are in the repo.

## README examples (request -> skills)

- Godot double jump -> `godot-2d-movement` + `platformer`
- Unity RPG inventory -> `unity-scriptableobjects` + `rpg` + `save-systems`
- Ebitengine 2D puzzle -> `ebitengine-game` + `puzzle`
- Defold player movement -> `defold-core` + `input-systems`
- Matching pixel-art set -> `create-game-assets` + engine importer
- Save slots -> `save-systems`; itch upload with butler -> `itch-publish`

## Groups

- Engine skills, 50: Godot 16 (targets 4.7), Unity 9 (6.3 LTS), Unreal 6 (5.8), Ebitengine 1, web 6 (Phaser, PixiJS, three.js, with migration notes), other 13 (Bevy, pygame, LÖVE, Defold, a Roblox set). Each pinned to a version.
- Discipline skills, 15, engine-agnostic: assets, AI, procedural generation, dialogue, saves, audio, shaders, physics, level design, input, game feel, UI/UX, cameras, performance.
- Genre templates, 9: platformer, roguelike, RPG, FPS, tower defense, card, visual novel, survival-crafting, puzzle. `platformer` covers coyote time, jump buffering, variable jump height, fall gravity, plus a jump calculator.
- Workflows, 5: game-docs, game-jam, prototype-fast, itch-publish, steam-publish (butler channels, SteamPipe depots, build scripts, beta branches, .SetLive).

## How the router picks

1. Engine from project files: `project.godot` Godot, `*.uproject` Unreal, `go.mod` with ebiten Ebitengine, `package.json` with three three.js; asks only if unsure.
2. Task type: concept, genre or shipping step.
3. Loads only matches: engine basics, then concept, then genre; re-picks when you change direction. Engines are exclusive; others stack.
- Reads the project's pinned engine version first: if older than the skill baseline, avoids newer APIs; if newer, points to official migration notes.
- README demo: double jump on Godot loads 2 skills and skips the other 76.

## Eval

366 prompts in four groups, selector sees only names and descriptions; Opus 5.5 on the final version:
- 237 should-trigger: 98.7%
- 79 near-miss should-not-trigger: 97.5%
- 30 multi-skill: 80%
- 20 no-skill: 100%
- A smaller model went from 91.1% to 96.2% on near-misses.
- Project caveat: model-graded, not user-tested, one run per cell; treat small gaps as ties.

## Q&A on APIs and limits

- Most skills need no paid API. A few call external MCP services needing a key and money; check `SKILL.md` for external dependencies.
- `create-game-assets` generates no images itself. It sets the process: art style, asset list, sizes and alpha, review of each image, a report script. Uses an image tool (e.g. an imagegen skill) only if one is installed; otherwise licensed asset packs or grey-box placeholders. Asks before batch-running per-image paid APIs.
- None of the 79 does image or video generation.
- `audio-design` is mixing (buses, loudness, ducking, layered music) with engine audio APIs (Godot, Unity mixer, FMOD, Wwise), not text-to-audio.
- No separate image account needed unless you do art; any tool works.
- Skills cover concrete tasks, not a finished game; pair with a workflow project such as Claude Code Game Studios: "一个管流程，一个管手艺".
- Despite the title, almost nothing on WeChat mini games; publishing coverage is itch and Steam.
