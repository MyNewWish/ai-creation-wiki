# Claude Code Game Studios

> Sources: Donchitos, Claude-Code-Game-Studios GitHub README and repository metadata, collected 2026-12-10; AI愚人众 (WeChat), "开源一人游戏工作室三选一", 2026-12-05; 一人AI作坊 (WeChat), "49个游戏代理人帮你开发各种小游戏", 2026-12-15; 阿棠Nora (WeChat), "4.3万+ Star！把Claude Code变成游戏工作室", 2026-12-23
> Raw: [claude-code-game-studios-readme](../../raw/ai-game-creation/claude-code-game-studios-readme.md); [ai-yuren-three-way-pick](../../raw/ai-game-creation/2026-12-05-open-source-one-person-game-studio-three-way-pick.md); [yiren-ai-zuofang-49-agents](../../raw/ai-game-creation/2026-12-15-49-game-agents-claude-code-game-studios.md); [atang-nora-design-doc-first-cost](../../raw/ai-game-creation/2026-12-23-ccgs-design-doc-first-cost.md)
> Updated: 2026-12-27

## Overview

Claude Code Game Studios (Donchitos/Claude-Code-Game-Studios, MIT) is a **project template** you clone and open in Claude Code. It turns Claude Code into a game studio built from agents, skills, hooks and rules. It is the most-starred agent game-dev repo in this wiki: 42854 stars as of collection; created 2026-02-12.

## Light path: `/prototype`

1. **Questions.** One round of genre-specific questions. "you pick" is accepted.
2. **Brief.** A one-page brief in `design/game-brief.md`.
3. **Build.** A browser game in `prototypes/<name>/` that opens with a double-click.
4. **Checks.** It runs scripted key presses in a headless Chrome/Edge, fixes unreadable text and freezes, and marks each brief line as built, missing or broken. The handover card ends "Not yet played by a person".

After that you can:
- **Change it by asking.** Each accepted change is a checkpoint, and you can get a tweak panel with sliders.
- **Share a clean copy.**
- **Grow it into a Vite + TypeScript project,** adding one feature per sitting with a seeded replay after each.
- **Finish it** with `/cut`.

A vague idea such as "a racing game" first gets two or three one-line pitches to pick from. At around nine stories or features it offers to switch to studio mode (一人AI作坊).

## Cost and speed vs bare Claude Code (阿棠Nora)

A WeChat review walks through a Frogger-style road-crossing game. The template fills in controls, visuals and selling points from one idea, and marks its assumptions as **guessed** for you to confirm (arrow-key grid hops, keys 1 to 4 to switch seasons). It then generates an engine-free HTML prototype with code-drawn sprites and a self-check report linking evidence screenshots.

- **The self-check is shallow.** It catches hard failures (won't open, a missing button), not feel or traffic fairness. Hence "Not yet played by a person".
- **The cost gap.** An unnamed benchmark the review cites built the same small game in **38 秒 for about 0.15 美元** with bare Claude Code, and in **19 分钟 for about 5 美元** with the template. The extra goes to the design doc, task breakdown and acceptance screenshots.
- **The review's rule.** To test a small idea in ten minutes, just have the AI write code. If you'll polish a system for weeks and fear forgetting early decisions, the template pays off.

## Studio mode

For teams or long projects:

| Category | Count |
|---|---|
| Agents | 49 |
| Skills | 75 |
| Hooks | 15 |
| Rules | 14 |
| Templates | 62 |

The agents are arranged in a studio hierarchy with three tiers, starting with directors (creative-director, technical-director, producer). Studio mode adds design docs per system, ADRs, epics and sprints, phase gates, and `team-*` pipelines.

## Engines

Web is the default. Godot 4, Unity and Unreal Engine 5 are also supported via `/setup-engine`.

## Evidence

The README reports its own limited testing:
- In a blind comparison, briefs generated from its questions beat hand-written briefs on three game ideas.
- One game was grown through six stories into a game the tester would keep building.
- The engine route is "Not yet shown".
- **Rigor levels.** In the README's own comparison, `minimal` (the default) wrote 1 document (the one-page brief) before coding, taking 0 min. `standard` wrote 30 documents and took 58 min. Both games ran and passed tests, but two blind reviewers and a human playtest ranked the `standard` build last: the extra 29 documents bought traceability, not fun. `system_overrides` raises the rigor for a single system. Any visible change still needs the game launched, looked at, and a screenshot kept in `production/qa/evidence/`, even under `minimal`.
- A third-party review (AI愚人众, 2026-12-05) cites another README comparison: the same requirement was built as four games at different levels of rigour. The version that wrote 30 documents before starting was ranked last by two blind reviewers and one human playtest, which is why the default is the lightest level.

## Roster and command catalog (一人AI作坊)

The article names all 49 agents and all 75 commands, in five agent groups and eight command groups. It says the command groups are the official categories from `studio-tests/catalog.yaml`.

| Agent group | Count | Examples |
|---|---|---|
| Directors | 4 | creative-director, technical-director, producer, art-director |
| Department leads | 7 | lead-programmer, qa-lead, narrative-director, audio-director, game-designer |
| Specialists | 15 | gameplay-programmer, ai-programmer, technical-artist, prototyper, world-builder |
| Engine specialists | 15 | five each for Godot (GDScript, C#, shaders, GDExtension), Unity (UI, shaders, DOTS, Addressables), Unreal (Blueprint, GAS, UMG, replication) |
| Operations and support | 8 | devops-engineer, release-manager, live-ops-designer, economy-designer, localization-lead |

The article counts art-director as a director. The README's model note names only three directors (the ones that request Opus), so the two sources group the top tier differently.

| Command group | Count | Examples |
|---|---|---|
| Gates and reviews | 4 | `/gate-check` (PASS, CONCERNS or FAIL), `/design-review` |
| Story readiness | 2 | `/story-readiness`, `/story-done` |
| Scaffolding | 7 | `/create-epics`, `/create-stories`, `/dev-story`, `/vertical-slice` |
| Documents | 7 | `/design-system`, `/art-bible`, `/create-architecture` |
| Checks | 12 | `/balance-check`, `/scope-check`, `/perf-profile`, `/security-audit` |
| Sprints | 6 | `/sprint-plan`, `/milestone-review`, `/patch-notes` |
| Team orchestration | 9 | `/team-combat`, `/team-audio`, `/team-release`, `/team-qa` |
| Everyday tasks | 28 | `/prototype`, `/next-step`, `/setup-engine`, `/asset-spec`, `/hotfix`, `/day-one-patch` |

## What it does not generate (一人AI作坊)

- **No generation APIs.** The core work (code, design, tests, release) needs no image or video API.
- **Images:** `/asset-spec` writes no images. It writes a prompt per asset (shape language, palette, composition, exclusions), which you paste into Midjourney, Stable Diffusion or a similar tool and pay for there. The project lists calling image APIs as future work. Its plan is to read any API key from an environment variable, never from project config, but none of that code exists yet.
- **Audio:** `/team-audio` designs the mix (buses, volume sliders, ducking music under dialogue) but generates no sound.
- **Video:** none of the 49 agents or 75 commands produce video.

For generated art, pair it with an asset pipeline such as those in [AI 3D and motion tools compared](../ai-3d-and-motion/ai-3d-and-motion-tools-compared.md).

## Practical notes (AI愚人众, 2026-12-05)

- **Engine layout.** The code root follows the engine: Godot uses `src/`, Unity only `Assets/`, Unreal `Source/`.
- **Collaboration protocol.** Agents ask first, offer 2 to 4 options, you decide, and drafts are written only after you review them.
- **Prerequisites.** Git, Python 3 and Bash. On Windows, use the Bash bundled with Git for Windows; without it the hooks skip themselves.
- **Start at the root.** Open Claude Code in the folder with `CLAUDE.md` and `project.yaml`. Starting in a subfolder such as `src/` skips the hooks and path rules, so it looks as if nothing happens.
- **Maintenance signal.** On 12-05 it had 96 open issues and the last push was on 11-09. Stars grew from about 36297 (11-07) to 42027 (12-05).

## See Also

- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Awesome GameDev Agent Skills](awesome-gamedev-agent-skills.md)
- [OhMyGame](ohmygame.md)
- [OpenGame](opengame.md)
- [Kidult Games' six-agent Unity workflow](kidult-games-six-agent-unity-workflow.md), a hand-built six-role harness for Unity 6
- [15 open-source projects for making a game alone](solo-game-dev-15-open-source-projects.md): the @MarkBaii list mapped to wiki pages, grey-box-first advice
- [Mercy Creek](mercy-creek.md): one person + Claude Code, docs-first, screenshot review and a PlayBot that plays every ending
