# tibo.dog and pstack: poteto's four-day agent-built game

> Sources: EchoVerse 回响宇宙, Poteto 4 天做出 201 万人围观的爆款游戏，她 80% 的时间都在玩, 2026-12-18; cursor/plugins pstack README, collected 2026-12-18
> Raw: [2026-12-18-poteto-tibo-dog-four-days-pstack](../../raw/ai-game-creation/2026-12-18-poteto-tibo-dog-four-days-pstack.md); [pstack-readme](../../raw/ai-game-creation/pstack-readme.md)
> Updated: 2026-12-18

## Overview

tibo.dog is a Vampire Survivors-like web game by Lauren Tan (poteto). She was on the React Compiler core team and now builds Grok Bot at xAI.

Per the article, it was made in 4 天, merged about 1,150 个 PR, and was viewed by over 201 万 people. It had no CI server: AI agents ran every check before merging. Asked what it took, she said 「我 80% 的时间都在试玩」.

The method behind it is her open-source skill pack **pstack** (MIT, in cursor/plugins). Its premise is that the human is the bottleneck. So she encodes engineering judgment as structure and machine checks, and keeps only play-testing for herself.

## The game

- **Format:** plays inside an X post card or full screen. You are Tibo with up to three dogs and auto-firing potato weapons, surviving 20 分钟 of zombie waves.
- **Budgets:**
  - 500 enemies on screen at a steady 60 fps on a mid-range phone;
  - a first load of about 124 KB compressed;
  - no external asset files: music and SFX are synthesized in the browser by a Game Boy-style chip, and pixel art is drawn in code from one shared palette.
- **Content:**
  - an intro story mode;
  - four difficulties from easy to nightmare;
  - 17 种语言 after launch;
  - a localized share image per run.
- **Timeline:**
  - first commit 10 月 28 日, authored by cursoragent and poteto;
  - focused work from the Friday evening, 10 月 30 日;
  - launch 11 月 1 日;
  - by 11 月 2 日 plays neared 10 万局.

## The loop

1. She plays a run and notes what feels wrong or not fun.
2. She dumps a pile of feedback on her Grok Bot.
3. The Bot directs AI agents in Cursor to change code and open PRs.
4. The agents run all checks and merge only when they pass. She plays the next run.

## Where corrections go: the inverted pyramid

Her earlier talk, I shipped 2000 (good) PRs last month, ranks where to put each correction, highest leverage first:
1. **The codebase itself:** architecture, strict types and boundaries. Agents copy existing patterns, so make the easy way the correct way.
2. **Static analysis:** lint, types, tests and formal verification. These catch errors cheaply and early.
3. **Prose:** docs and Agent Skills. Keep these minimal, because the agent has to choose to follow them.
4. **Human review:** the layer that scales worst, so it comes last.

Most of the tibo.dog practices sit in the top two layers.

## Structure and checks in tibo.dog

- **Context in the file path.** Per-frame and per-tick code must live in `.hot.ts` files. A lint rule bans allocation there (object literals, closures, `new`), so an agent cannot write code that triggers GC stutter.
- **Own the engine.** Three.js only renders. Simulation, post-processing and audio synthesis are her own code, with clear boundaries.
- **No comments, enforced by lint.** If code needs explaining, rename it or add a test. Her reason: agents write plausible comments to excuse temporary patches, and other agents then copy the patch pattern across the codebase.
- **Every bug becomes a lint rule.** The Bot writes a targeted rule so the same mistake cannot recur. pstack's `/correct` skill generalises this: it fixes a repeated mistake at the highest level that works (architecture, then types, lint and CI, then tests, with docs last).
- **TLA+ formal verification** of each major state machine: intro story, cutscenes, pause menu and level-up card choice.
  - The intro state machine diagram marks 11 real bugs that TLA+ found. Examples: the 8 秒 auto-pick countdown cutting off tutorial dialogue, and auto-pick firing while the tab was in the background.
  - Caveat she admits: the spec and the code can drift apart, and nothing forces them to stay in sync.
- **Machine-judged acceptance:**
  - deterministic simulation, with the server replaying each high-score run to verify it (old replays kept compatible);
  - a ~124 KB bundle budget that fails the build when exceeded;
  - headless bots that play many runs, so difficulty is tuned to measured survival rates.

## pstack

- **Install:**
  - Cursor: `/add-plugin pstack`;
  - Claude Code: `/plugin marketplace add cursor/plugins`, then `/plugin install pstack@cursor-plugins` (commands get a `pstack:` prefix).
- **Setup:**
  - `/setup-pstack` picks models per role and a reasoning budget.
  - It then offers `/create-verification-skill`, which teaches the agent to drive your app like a user. The guide calls this the best-value step.
  - It also offers `/create-formal-verification-skill`, for state machines, retries and concurrency.
- **`/poteto-mode`** is the front door. It matches the task to a playbook, copies the playbook's steps into a todo list, calls other skills as needed and ends with evidence.
  - Playbooks cover bug fix, perf, hillclimb, feature, refactoring, babysit, shipping, autonomous and overnight runs, and more.
  - The article says 23 workflows; the README and guide at collection say twenty-two playbooks.
- **Size:** at collection, version 0.15.51 with 60 skill folders, many of them named engineering principles. Examples: `/in-your-own-words`, `/sharpen`, `/how`, `/why`, `/architect`, `/arena`, `/swarm`, `/interrogate`, `/correct`, `/no-prose`, `/no-comments`, `/tdd` and `/blast-radius`.
- **Prompting advice (from the pstack guide, per the article):** state at most the goal, a pass/fail completion condition, the evidence you want, known clues and real constraints. Never say how to do it, or what you guess the cause is.
- **Overnight runs** need a goal, a completion condition, permissions and what to do when stuck. 「做四个小时」 is not a completion condition.

## Her turn against adversarial review

On 11 月 3 日 she wrote that adversarial multi-agent review mostly wastes tokens, because:
- reviewer agents lack the business context and nitpick;
- the coding agent accepts every comment and overfits the PR.

She turned down pstack's `interrogate` skill and said she might remove it. She now bets on empirical verification (run it and measure) and formal verification. At collection the skill is still in pstack. It is now described as different models trying to break a diff, keeping only findings that a run proves.

## See Also

- [Viral AI-made web games of 2026](viral-ai-made-web-games-2026.md)
- [Kidult Games' six-agent Unity workflow](kidult-games-six-agent-unity-workflow.md), another split where agents build and humans judge
- [Claude Code Game Studios](claude-code-game-studios.md), a role-based agent studio, against pstack's check-based approach
- [Retention design for AI-made casual games](../game-design-cases/retention-design-for-ai-made-games.md)
- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Don't generate the whole game first: an eight-stage AI game workflow](eight-stage-ai-game-workflow.md)
- [Rattle (Anthropic)](../ai-coding-agents/rattle.md), a language where agents write code together with machine-checked proofs
