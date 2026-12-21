# Kidult Games' six-agent Claude Code workflow for Unity 6

> Sources: 游侠精灵 (WeChat), "一个人带6个AI做手游，策划、程序、UI和测试怎么分工？", 2026-12-16
> Raw: [2026-12-16-kidult-games-six-ai-agents-unity-mobile-games](../../raw/ai-game-creation/2026-12-16-kidult-games-six-ai-agents-unity-mobile-games.md)
> Updated: 2026-12-21

## Overview

A solo developer at Kidult Games makes mobile games in spare time, alongside a full-time job. They run a six-role AI team inside Claude Code:
- a leader that only assigns work
- a game designer
- a technical designer
- a programmer
- a UI designer
- a reviewer

The developer makes the calls on game feel and edge-case rules. They published this Unity 6 workflow on December 10 in r/ClaudeGameDev. Their shipped Google Play game, *Monster Bonk*, was built with the previous version of the setup; the six-role version is being refined on a new project.

It is a hand-built harness rather than a packaged template like [Claude Code Game Studios](claude-code-game-studios.md). The same ideas recur: one controller per task, written acceptance conditions, and a human playtest gate.

## The pipeline

| Role | Model | Job |
|---|---|---|
| Leader | Haiku | Checks project state and routes cards; writes no code. Only one card may be in development at a time |
| Game designer | Opus | Interviews the developer topic by topic; writes a modular design doc, the game flow and 9∶16 portrait sketches; puts only minimum-playable features on the board first |
| Technical designer | Opus | Reads existing code, UI assets and Unity docs; turns a request into requirements, a design, implementation steps and testable acceptance conditions |
| Programmer | Sonnet | Works through Unity MCP; writes C# logic and tests |
| UI designer | Sonnet | Builds Unity UI Toolkit layout and styles; reads results from logic rather than recomputing them |
| Reviewer | Sonnet | Runs the full EditMode and PlayMode test suites, checks the design docs were updated, marks the card done and commits locally. **It cannot edit code** |

Two human locks sit on the board:
- **`SPEC_READY`:** the developer settles rules and edge cases before any code is written.
- **`REVIEW_READY`:** the developer playtests in Unity.

The article's example card is *Monster Bonk*'s win rule:
- On a normal level, the crystal surviving the timer means a win.
- On a boss level, the timer ending with the boss alive means a loss.
- A boss killed early must not be overwritten by a later timer event.
- One question is left for the human: what if the last stone hits the boss in the same frame the timer hits zero?

Splitting logic from UI means restyling "Victory" never touches the win rule. A playtest can still reveal feel problems even when the result is correct, such as a defeat popup hiding the final hit.

The article checked the rule with a separate Python toy. With the level type missing, a boss with 12 HP left was wrongly scored a win. Adding "normal level, or boss HP is zero" fixed all three cases. *Monster Bonk*'s own code was not run.

## The games

- **Monster Bonk.** Inverted pinball as tower defence. You time a stone drop from a sliding dispenser; the stone bounces off pegs onto monsters.
  - 12 special peg types, among them freeze, ignite, teleport and split.
  - A normal level lasts about 30 seconds, and coins and upgrades are kept after a loss.
  - The store lists 12 worlds and 120 levels.
- **Nook.** An earlier merge game built with five AIs on the same card-based process. Its core design rule is that the player can never lose.
  - A 6×6 board and sessions of 3 to 5 minutes. The anti-deadlock algorithm was not published.
  - The reviewer ran Unity tests from the command line. A card closed and code merged only when unit tests and structure checks passed.
  - The developer reports 30 days from an empty project to 15 rooms, with UI, tests and Google Play submission. They give no daily hours and no manual baseline.

## Lessons on cost and drift

- **What went wrong.** Early on, the usage quota ran out first. Every newly dispatched agent re-read the entire design doc, tech spec and task board. Agents in a later session sometimes rewrote classes that already existed.
- **Fixed task IDs** such as `TASK-006`, so an agent reads only its own section and renamed titles don't break lookups.
- **Two ledgers** checked before any work: `dev_design.md` for existing classes and their relations, and `art_design.md` for art and UI assets.
- **Fun stays human.** The reviewer catches wrong APIs, and with test coverage it can catch a win screen shown while the boss is alive. Whether a stone bouncing between pegs feels tense or slow needs a person to play it.

The article's one-evening suggestion: take the rule that keeps breaking. Have one AI write it as three pass/fail cases and another implement it, then play the riskiest last second yourself.

## See Also

- [Claude Code Game Studios](claude-code-game-studios.md), a packaged template that also insists a person plays the build before it counts
- [Sac's Little Prince AI 3D game workflow](sac-little-prince-ai-3d-game-workflow.md), another Unity pipeline driven by coding agents
- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Unity Spark](unity-spark.md), Unity's own chat-to-game tool
- [tibo.dog and pstack](tibo-dog-pstack.md), agents gated by lint, TLA+ and replay checks while the human only play-tests
- [Don't generate the whole game first: an eight-stage AI game workflow](eight-stage-ai-game-workflow.md)
- [TJ Codely in Unity: 《豆豆 Dusty》](tj-codely-dusty-unity.md): Unity 中国 agent; design doc to itch.io demo; four-part change briefs
