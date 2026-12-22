# 别让AI随便生成1000关 (Don't let AI randomly generate 1000 levels)

> Source: https://mp.weixin.qq.com/s/u9VhQ3bg-tMw57VdK9x1jw
> Collected: 2026-12-22
> Published: 2026-12-19 (WeChat account 露西AI笔记)

> **Note:** The post is the author's copyright and is not reproduced. It is an image post: one infographic (in three image variants) plus a short caption. This excerpt paraphrases both in English, keeping names and numbers.

## Facts the wiki cites

- Thesis: generating 1000 game levels with AI is easy; the hard part is making every level solvable, fun and of reasonable difficulty.
- The efficient approach is a level production pipeline with four steps:
  1. Level template (关卡模板): defines rules, mechanics and difficulty parameters. The infographic's examples of rules are pushing boxes, reaching a goal and avoiding obstacles; difficulty parameters are map size, box count, trap density and path complexity.
  2. Level generator (关卡生成器): combines different mechanics and parameters to make levels in batches. The infographic shows tiles such as boxes, boulders, targets, water, spikes, pressure plates, gears and bushes.
  3. Solver verification (求解器验证): automatically checks that each level has a solution and filters out invalid ones.
  4. Difficulty evaluation (难度评估): analyses move count and strategic complexity to arrange a difficulty curve. The infographic shows three tiers: one star (入门, learn the rules), two stars (进阶, combine mechanics) and three stars (挑战, complex paths and multiple constraints), with the checks: difficulty rises, pacing is smooth, growth continues.
- Do not treat AI as a tool that keeps generating levels; let it help build a sustainable level production system.

## Short quote

- "不是生成更多，而是稳定生产好关卡" (not generating more, but reliably producing good levels).
