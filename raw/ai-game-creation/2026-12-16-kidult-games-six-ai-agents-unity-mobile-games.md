# 一个人带6个AI做手游，策划、程序、UI和测试怎么分工？

> Source: https://mp.weixin.qq.com/s/IdxvB5GG4FmLmBtk7dDoUA (WeChat article by 游侠精灵)
> Collected: 2026-12-17
> Published: 2026-12-16

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English (names, numbers and file names verbatim), plus a few short quotes. Read the original at the source link above.

## Subject

- An indie developer at Kidult Games (full-time job, makes games in spare time) set up a six-role AI team in Claude Code: game designer, technical designer, programmer, UI designer, reviewer, plus a leader that only assigns work. Game feel is decided by the developer.
- On 12 月 10 日 (December 10) the developer published this Unity 6 workflow (Reddit r/ClaudeGameDev post "My 6-agent Claude Code harness for Unity 6 GDD…"). *Monster Bonk*, already on Google Play, was built with the previous version; the six-role setup is being refined on a new project.

## Monster Bonk (the example game)

- Inverted pinball as tower defence: a stone dispenser slides across the top; tap to drop a stone that bounces off pegs onto one-eyed monsters; tap dropped coins before they vanish.
- 12 种特殊钉 (12 special peg types: freeze, ignite, teleport, split…); board can be rerolled. A normal level lasts about 30 秒. Coins and upgrades are kept after a loss; late game drops two or three stones per tap.
- Store listing: 12 个世界、120 关 (12 worlds, 120 levels).
- Win rule: normal level — crystal survives the timer → win. Boss level (WORLD BOSS) — timer ends with the boss alive → lose even if the crystal is untouched.

## The six-agent pipeline

- Leader runs on Haiku: no coding; checks project state and routes tasks. Only one card may be "in development" on the board at a time.
- Station 1 — game designer (Opus): interviews the developer by topic, writes a modular design doc, game flow and 9∶16 portrait sketches; puts only minimum-playable features on the board first.
- Station 2 — technical designer (another Opus): reads existing code and UI assets, then Unity docs; writes requirements, design and implementation steps as acceptance conditions. Flow stops at SPEC_READY (first human lock): the developer decides rules and edge cases (e.g. last stone hits the boss in the same frame the timer hits zero).
- Station 3 — programmer and UI designer, both Sonnet. Programmer works through Unity MCP, writing C# logic and tests; UI designer handles Unity UI Toolkit structure and styles. Logic outputs only a result; the UI reads it to choose a panel.
- REVIEW_READY is the second human lock: the developer playtests in Unity.
- Station 4 — reviewer (Sonnet): runs full EditMode and PlayMode tests, checks design docs are updated, marks the card done and commits locally. It has no permission to edit code.

## The article's own check

- The article ran an independent Python toy with three inputs at timer end (crystal intact). A first version that ignored level type returned win for all: normal → win (correct); boss with 12 HP left → win (wrong); boss already defeated → win (correct). Adding "normal level, or boss HP is zero" gave win, lose, win. Monster Bonk's source was not run.

## Nook (earlier five-agent project)

- On 9 月 7 日 (September 7) the developer published a project write-up from start to store submission for *Nook*, a merge game with a rule that the player can never lose. 6×6 board; generators give materials; merge pairs; deliver to neighbours; sessions of 3 到 5 分钟 (3 to 5 minutes). Anti-deadlock algorithm not published.
- Leader split features into Markdown task cards; programmer did C# logic, UI designer the task bar; reviewer launched Unity tests from the command line; cards closed and code merged only when unit tests and structure checks passed.
- Per the developer: 30 天 (30 days) from empty project to 15 个房间 (15 rooms) designed, UI, tests and Google Play submission, with five AIs. No daily hours or manual baseline published.

## Cost lessons (August write-up)

- Early runs: each dispatched AI re-read the whole design doc, tech spec and task board; a later session could rewrite a class an earlier one already wrote. Usage quota ran out first.
- Fixes: fixed task IDs such as TASK-006 (read only that section); two ledgers — dev_design.md (existing classes and relations) and art_design.md (art and UI assets) — checked before work; "is it fun" kept for the human.

## Sources listed by the article

- https://www.reddit.com/r/ClaudeGameDev/comments/1yhiaet/my_6agent_claude_code_harness_for_unity_6_gdd/
- https://play.google.com/store/apps/details?id=com.kidultgames.monsterbonk
- https://play.google.com/store/apps/details?id=com.kidultgames.nook
- LinkedIn posts by Kidult Games (Nook write-up; task IDs and quota; playtest and review tools)
