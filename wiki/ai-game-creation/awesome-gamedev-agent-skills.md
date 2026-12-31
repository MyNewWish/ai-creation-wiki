# Awesome GameDev Agent Skills

> Sources: Abhishek Barali (gamedev-skills), awesome-gamedev-agent-skills GitHub README and repository metadata, collected 2026-12-10; 一人AI作坊 (WeChat), "79个游戏skill帮你开发微信小游戏", 2026-12-14; 开源食谱 (WeChat), "想用 AI 做游戏的，这个 GitHub 项目一定要", 2026-12-11
> Raw: [awesome-gamedev-agent-skills-readme](../../raw/ai-game-creation/awesome-gamedev-agent-skills-readme.md); [2026-12-14-79-game-skills-for-wechat-mini-games](../../raw/ai-game-creation/2026-12-14-79-game-skills-for-wechat-mini-games.md); [2026-12-11-awesome-gamedev-skills-79-skills-12-engines](../../raw/ai-game-creation/2026-12-11-awesome-gamedev-skills-79-skills-12-engines.md)
> Updated: 2026-12-31

## Overview

awesome-gamedev-agent-skills (gamedev-skills/awesome-gamedev-agent-skills, Apache-2.0) is a pack of **79 game-dev Agent Skills plus a router** covering 12 engines. As of collection: 14357 stars; created 2026-06-24. A WeChat article by 一人AI作坊 reports "一百七十万次安装" (about one point seven million installs). The engines are:
- Godot, Unity and Unreal
- Ebitengine
- Phaser, PixiJS and three.js
- Bevy, pygame and LÖVE
- Defold and Roblox

## How it works

- **The router.** You never name skills. On each request the router:
  1. detects the engine from project files (`project.godot`, `*.uproject`…)
  2. reads the task (a concept, a genre or a shipping step)
  3. loads only the matching 2 or 3 skills: engine basics, then the concept, then the genre
- **Example.** "add a double jump to my Godot player" loads `godot-2d-movement` + `platformer`.
- **Asset workflow.** `create-game-assets` locks a visual target, builds asset families, normalizes outputs deterministically and checks them in-game.
- **Verification.**
  - Skills are written from official docs and pinned to current releases, e.g. Godot 4.7.2, Unity 6.3 LTS, Unreal 5.8, Phaser 4.2.1 and three.js r187, checked 2026-11-11.
  - Code examples were run or compiled for 10 of the 12 engines.
  - In 366 blind test prompts the right skill loaded for 98.7% of requests that needed one.
  - **Eval breakdown (from the WeChat article).** The 366 prompts were split into four groups:
    - 237 that should trigger a skill: 98.7% correct for Opus 5.5 on the final version
    - 79 near-misses that should not trigger: 97.5%
    - 30 that need two or three skills together: 80%
    - 20 that need none: 100%
  - A smaller model improved from 91.1% to 96.2% on the near-miss group. The selector saw only skill names and descriptions.
  - The project itself notes the eval is model-graded, not user-tested, and each cell was run once, so small gaps count as ties.
- **Version-aware.** Per the article, the router first reads the project's pinned engine version. If the project is older than a skill's baseline, the skill avoids newer APIs. If it is newer, the skill points to the official migration notes. Engine skills are mutually exclusive; discipline, genre and workflow skills stack.

## What it does not do

From the WeChat article's Q&A:
- **No media generation.** None of the 79 skills generates images or video. `create-game-assets` sets the art rules: style, asset list, sizes, alpha and per-image review. It calls an image-generation tool only if one is installed in the workspace. Otherwise it falls back to licensed asset packs or grey-box placeholders, and it asks before batch-running paid generation APIs.
- **Audio means mixing, not generation.** `audio-design` covers buses, loudness and ducking with engine audio APIs (Godot, Unity mixer, FMOD, Wwise). It does no text-to-audio.
- **A few MCP-based skills cost money.** Some skills call external MCP services that need an API key and may cost money. Check a skill's `SKILL.md` for external dependencies.
- **No complete game.** The skills cover concrete tasks and don't build a finished game. The article pairs them with a workflow project such as [Claude Code Game Studios](claude-code-game-studios.md): "一个管流程，一个管手艺" (one handles the process, the other the craft).
- **Little about WeChat mini games.** Despite the article's title, it says almost nothing about them. Its publishing coverage is `itch-publish` and `steam-publish`.

## Install

- **Any agent:** `npx skills add gamedev-skills/awesome-gamedev-agent-skills`. This works with Claude Code, Cursor, Codex, Gemini CLI, Copilot, Kiro and others.
- **Claude Code plugin marketplace:** install a `router` plus a per-engine bundle. The README advises this when you already have many skills, because Claude Code truncates skill listings past a budget.

## Practical caveats (开源食谱)

A WeChat review lists three things to know before installing:
- **Node.js 22.20 or newer** is needed for the installer.
- **Don't install every skill.** Agents have a text budget for skill listings, and too many installed skills make selection less accurate. This matches the README's advice to install the router plus one engine bundle.
- **Not every engine was run in a real editor.** Unity Editor, Unreal Editor, Roblox Studio and Godot C# .NET builds haven't been exercised in their real editors, and the tests are model-graded rather than checked by real users.

## See Also

- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Godogen](godogen.md)
- [Three.js Game Skills](threejs-game-skills.md)
- [Claude Code Game Studios](claude-code-game-studios.md)
- [Ten popular agent skills for making small games](ten-popular-game-skills.md): ranked shortlist incl. game-feel and threejs-game-ui-designer
- [Alderford game skills](mengto-alderford-game-skills.md): video-to-three.js spell VFX, multipart Tripo3D rigs, AAA visual QA loop
- [Agent-skill supply-chain attacks](../ai-coding-agents/agent-skill-supply-chain-attacks.md): poisoned skills.sh packages, the AI-Hulud worm and leaked settings.local.json; how to vet a skill
- [earshot](../speech-and-voice/earshot.md): sound effects for coding agents, rendered in code
- [15 open-source projects for making a game alone](solo-game-dev-15-open-source-projects.md): the @MarkBaii list mapped to wiki pages, grey-box-first advice
- [darwin-skill](../ai-coding-agents/darwin-skill.md): evolve agent skills by blind-comparing real outputs with held-out tests; keep or roll back
