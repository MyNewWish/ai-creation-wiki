# Claude Code Game Studios

> Sources: Donchitos, Claude-Code-Game-Studios GitHub README and repository metadata, collected 2026-12-10; AI愚人众 (WeChat), "开源一人游戏工作室三选一", 2026-12-05
> Raw: [claude-code-game-studios-readme](../../raw/ai-game-creation/claude-code-game-studios-readme.md); [ai-yuren-three-way-pick](../../raw/ai-game-creation/2026-12-05-open-source-one-person-game-studio-three-way-pick.md)
> Updated: 2026-12-11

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
- A third-party review (AI愚人众, 2026-12-05) cites another README comparison: the same requirement was built as four games at different levels of rigour. The version that wrote 30 documents before starting was ranked last by two blind reviewers and one human playtest, which is why the default is the lightest level.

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
