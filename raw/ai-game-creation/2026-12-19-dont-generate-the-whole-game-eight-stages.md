# “用 AI 做游戏，千万不要上来就生成完整游戏”

> Source: https://mp.weixin.qq.com/s/wAb5dU_VV1gn_lk5hkkH3A (WeChat article by 宠物归宿朵朵)
> Collected: 2026-12-19
> Published: 2026-12-19

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English (names and numbers verbatim), plus a few short quotes. Read the original at the source link above.

## Points made by the article

- With Codex or Claude Code a runnable prototype comes fast, and a few more rounds add levels, skins, a shop and leaderboards; but after a few minutes of play the controls lack feel, the art has no unified style and the levels no design. Key line: 「AI 时代做游戏最大的陷阱，是把开发速度误认为产品能力。」
- Proposes eight stages:
  1. 竞品拆解 (competitor teardown): analyse design logic, not screens, along six dimensions — core loop, decisions, positive feedback, difficulty, content structure, monetisation. Example: Godot's open-source tutorial game 《Dodge the Creeps!》 shows a complete, clear core loop. Output is a gameplay analysis document guiding original design, not a cloning spec.
  2. 创意设计 (concept): find one memorable hook expressible in one sentence (what the player does, what feedback they get, why it is worth trying). Example: a vehicle-clearing game where each clear gradually completes a collectible pixel-art picture, versus merely swapping cars for trains or animals. Use sketches and cheap prototypes before committing.
  3. 美术定调 (art direction): fix colour, material, lighting, perspective, fonts, UI components, character proportions and motion style first; make a few benchmark assets, then mass-produce. Quality comes from consistency.
  4. 标杆关卡 (benchmark level): the most important stage — a Vertical Slice (垂直切片): for a casual puzzle game, one home screen and one polished level with final art, core mechanic, feel, sound, motion, difficulty and full clear feedback; replay it until it works. Quote: 「第一关都不好玩，后面1000关做得再快，也只是在规模化生产平庸。」
  5. 核心开发 (core engineering): rules engine, state, resources, level data, UI components, animation, performance; separate rules from presentation (clear conditions, legal moves, win/lose in an independent module, not in button handlers and animation callbacks) so generators, solvers and automated tests can be built.
  6. 批量生产 (mass production): build tools, not 1000 levels: a level generator proposes candidates, a solver checks solvability, a difficulty evaluator measures strategic complexity, a similarity checker filters duplicates. AI does ideas, themes and tools; deterministic programs do rule checks and batch work; humans judge fun.
  7. 自动验收 (automated acceptance): do not ask the agent "are you sure it's done?" — demand evidence: launch the game, perform actions, record results, screenshot the UI, validate level rules, detect bad states, test performance on target devices. Cites Anthropic's Building Effective Agents generator–evaluator workflow. Automation can judge solvability, UI overflow and stutter, not fun; experience acceptance still needs real players.
  8. 上线迭代 (launch and iterate): watch which level players quit at, which actions fail, whether they retry, whether they return the next day, whether ads hurt the experience; form a hypothesis, validate with data, then adjust — do not swing direction on a few comments.
- Provides a starter prompt for a coding agent: act as senior game engineer and designer; goal is to validate the core mechanic and final quality, not a full game; do teardown, original design, art direction and an interaction prototype; then build only the home screen and one final-quality benchmark level; no mass levels, shop or leaderboards yet; every iteration must deliver real run results, screenshots, an issue list and next steps; no scaling until the benchmark level passes human acceptance.
- The stages are not a rigid waterfall; small experiments need no full toolchain. Order to keep: 「先验证方向，再验证质量，最后验证规模。」 AI can multiply speed ten times, and errors ten times.
