# Don't generate the whole game first: an eight-stage AI game workflow

> Sources: 宠物归宿朵朵, “用 AI 做游戏，千万不要上来就生成完整游戏”, 2026-12-19; 露西AI笔记, “别让AI随便生成1000关”, 2026-12-19
> Raw: [2026-12-19-dont-generate-the-whole-game-eight-stages](../../raw/ai-game-creation/2026-12-19-dont-generate-the-whole-game-eight-stages.md); [2026-12-19-dont-let-ai-randomly-generate-1000-levels](../../raw/ai-game-creation/2026-12-19-dont-let-ai-randomly-generate-1000-levels.md)
> Updated: 2026-12-27

## Overview

This WeChat essay argues against prompting Codex or Claude Code for a complete game. A few rounds of dialogue can add levels, skins, a shop and leaderboards. But after a few minutes of play:
- the controls have no feel;
- the art has no single style;
- the levels have no design.

Its core claim: 「AI 时代做游戏最大的陷阱，是把开发速度误认为产品能力」. The trap is mistaking development speed for product ability.

It proposes eight stages, kept in one order: validate direction, then quality, then scale (「先验证方向，再验证质量，最后验证规模」).

## The eight stages

1. **Competitor teardown.** Analyse why a game is fun, not what its screens look like. Use six dimensions:
   - the core loop;
   - the player's decisions;
   - positive feedback;
   - difficulty;
   - content structure;
   - how monetisation fits the experience.

   Godot's tutorial game 《Dodge the Creeps!》 is the example of a small, complete core loop. The output is a gameplay analysis that guides original design, not a cloning spec.
2. **Concept.** AI will give you dozens of ideas. What matters is one memorable hook you can state in a sentence: what the player does, what feedback they get, and why it is worth trying.
   - A theme swap (cars to trains or animals) is not a new idea.
   - A vehicle-clearing game where each clear slowly completes a collectible pixel-art picture might be.

   Prototype cheaply before committing.
3. **Art direction before production.** Fix colour, material, lighting, perspective, fonts, UI components, character proportions and motion style. Make a few benchmark assets, then mass-produce. Quality comes from consistency, not from individually pretty assets.
4. **Benchmark level (vertical slice).** The essay calls this the most important stage. For a casual puzzle game, build one home screen and one level at final quality: art, mechanic, feel, sound, motion, difficulty and clear feedback. Replay it until it works. 「第一关都不好玩，后面1000关做得再快，也只是在规模化生产平庸」 — if level one isn't fun, faster production of the rest just scales mediocrity.
5. **Core engineering.** Build the rules engine, state, resources, level data, UI components, animation and performance. Keep rules apart from presentation: clear conditions, legal moves and win/lose logic go in their own module, not in button handlers or animation callbacks. That is what lets you later add generators, solvers and tests.
6. **Mass production with tools, not by hand.** Don't build 1000 levels; build a pipeline that makes them:
   - a generator proposes candidate levels;
   - a solver checks they can be solved;
   - a difficulty evaluator measures strategic complexity;
   - a similarity checker filters out duplicates.

   The split of work: AI does ideas, themes and the tools, deterministic programs do rule checks, and humans judge fun.
7. **Automated acceptance with evidence.** Never ask the agent "are you sure it's done?". Make it:
   - launch the game and perform actions;
   - screenshot the UI;
   - validate level rules;
   - detect bad states;
   - test performance on target devices.

   The essay cites Anthropic's Building Effective Agents for this generator–evaluator loop. Automation can check solvability, UI overflow and stutter, but not fun, so experience acceptance still needs real players.
8. **Launch and iterate.** Watch:
   - which level players quit at;
   - which actions fail;
   - whether players retry;
   - whether they return the next day;
   - whether ads hurt the experience.

   Form a hypothesis, test it with data, then adjust. Don't swing direction on a few comments.

## A starter prompt

The essay offers a brief to hand a coding agent. Its gist:
- Act as a senior game engineer and designer. The goal is to validate the core mechanic and final quality, not to ship a full game.
- Do the teardown, original design, art direction and an interaction prototype first.
- Then build only the home screen and one final-quality benchmark level.
- No mass levels, shop or leaderboards yet.
- Every iteration must deliver real run results, screenshots, an issue list and next steps.
- No scaling until a human accepts the benchmark level.

The author adds that the stages are not a rigid waterfall, and that small experiments do not need a full toolchain.

## How it lines up with other cases

- **Stage 6 already exists in open source.** [Water Sort Puzzle](../open-source-games/water-sort.md) generates each level once, checks it with a solver and hardens it toward a measured difficulty curve.
- **Stage 7 at its strictest is [tibo.dog and pstack](tibo-dog-pstack.md).** Agents merge only after lint, TLA+, replay and bundle-size checks pass, while the human mostly play-tests.
- **Stage 8 is the subject of [Retention design for AI-made casual games](../game-design-cases/retention-design-for-ai-made-games.md),** whose thesis is that AI solved development, not design.

## Stage 6 as a four-step pipeline (second source)

A second post, an infographic from 露西AI笔记, draws stage 6 as its own pipeline. It argues that generating 1000 levels is easy; what is hard is making every one solvable, fun and fairly difficult.

1. **Level template.** Sets the rules (push boxes, reach the goal, avoid obstacles) and the difficulty parameters: map size, box count, trap density and path complexity.
2. **Generator.** Combines mechanics in batches, from tiles such as boxes, boulders, water, spikes, pressure plates and gears.
3. **Solver.** Checks that every level can be solved and drops the ones that can't.
4. **Difficulty evaluation.** Scores move count and strategic complexity, then orders levels into tiers:
   - one star: learn the rules;
   - two stars: combine mechanics;
   - three stars: complex paths and several constraints at once.

Its closing line: 「不是生成更多，而是稳定生产好关卡」 (not more levels, but good levels produced reliably). It covers the same ground as the first essay's generator, solver and evaluator, but adds the **template** as an explicit first step. It does not include the first essay's similarity filter.

## See Also

- [Kidult Games' six-agent Unity workflow](kidult-games-six-agent-unity-workflow.md)
- [Sac's Little Prince: AI-assisted 3D game workflow](sac-little-prince-ai-3d-game-workflow.md)
- [Where a solo AI-made game earns money](../game-design-cases/four-platforms-for-solo-ai-games.md)
- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [awesome-gpt-6.3-astra-games](awesome-gpt-6.3-astra-games.md), hundreds of one-shot browser games, the pattern this essay warns against
- [Making real pixel-art games with AI](pixel-art-games-with-ai.md), an art-direction spec written as numbers
- [AAAWorld](aaaworld.md): benchmark evidence that player feedback beats checklist self-scoring when revising AI-made games
- [TJ Codely in Unity: 《豆豆 Dusty》](tj-codely-dusty-unity.md): Unity 中国 agent; design doc to itch.io demo; four-part change briefs
- [Why some AI-made Steam games sell](../game-design-cases/ai-made-steam-games-that-sell.md): three 76–83% positive cases and four rules
- [清智创游 and 陶泥工坊](qingzhi-chuangyou-taoni-workshop.md): one-shot as poison; AI-native game margins; Art + Coding agents; creator MCN
- [GPT-Ada game-dev lessons](gpt-ada-game-dev-lessons.md): CRITTERZ and Bite Size Town in two weeks; dozens of prototypes, self-built tools, long runs with acceptance checklists
- [12-role AI wuxia studio](twelve-role-ai-wuxia-studio.md): task board, role skills with folder scopes and acceptance commands, lab folders, versioned slices
- [20-minute prototype vs five-year game](twenty-minute-prototype-vs-five-year-game.md): three prompts to a one-file playable prototype, with a minimal-change lock
