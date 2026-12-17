# 没碰一行代码！Unity工程师用AI，10分钟做出手游核心玩法

> Source: https://mp.weixin.qq.com/s/odWzlWZHA3VMCHxdfb5nlA (WeChat article by 游侠精灵)
> Collected: 2026-12-17
> Published: 2026-12-17

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English (names, numbers and dates verbatim), plus a few short quotes. Read the original at the source link above. The article's own sources: Unity's 12 月 15 日 internal creation-contest recap and the three games' Unity Play pages.

## Context

- On 12 月 15 日 (December 15) Unity announced five winners of an internal AI game-creation contest. Unity Spark is a tool for building games through conversation.
- Unity Spark is still in a region-limited closed beta, not yet open in mainland China, and projects cannot yet be moved directly into the Unity Editor.

## Hyperwash (Manuel, Unity Android platform engineer)

- Casual mobile game from emptying a dishwasher: tap same-type dishes on the upper and lower racks to build a stack, swipe up to send them to the cupboard; limited trips per level.
- Manuel says he got the core gameplay running in Unity Spark in about 10 分钟 (10 minutes), never opened code and never moved a scene object by hand, then spent another 10 到 12 个小时 (10 to 12 hours) on it.
- Demo round 12: 21 items left, 11 trips. One fork shows +20; three forks preview 180 points for one trip. Sending them: trips 11 → 10, items 21 → 18, +180.
- A card explains glasses can stack with ordinary cups; a fourth cup raises the preview from 180 to 320. Sending 4: items 14 left, 9 trips left; total 590 → 910 (+320).
- Pans show "2 HANDS": ordinary dishes up to 5 per trip, heavy pans only 2. Two pans give 80 points.
- Score recalculates on every tap, so players learn the rule without reading a formula.
- Built with Spark: described unknown kitchenware in his native language; 3D objects partly from the Unity Asset Store, partly AI-generated; sound effects by Spark; a leaderboard added by asking once in chat; Spark optimised level transitions while he was at the gym. Unity did not publish his chat logs or per-feature timings.
- Article's suggested test (its own inference, not shown in the video): put the same four cups back and compare "2+2" (two trips at the 80-point rate = 160 and one extra trip) with "4 at once".

## Brock & Hazel (Andreas, product designer on Unity's graphics team)

- First game ever; normally works on rendering features such as volumetric fog. Theme: some problems get easy with the right partner.
- Badger Brock is heavy and pushes big obstacles; squirrel Hazel jumps gaps, glides and pulls mechanisms; the player switches between them.
- Workflow: generated a reference image with another AI tool to set Spark's art style; wrote long prompts for whole levels (sky island, water world), queued tasks and went to sleep; playtested level by level the next day.
- The article notes a one-line request 「两个角色合作开门」 (two characters cooperate to open a door) easily misses what the previous character keeps doing after a switch.
- Puzzle shown: badger stays on a glowing pressure plate while the player controls the squirrel to the lever; a wooden bridge appears. The case of the badger leaving the plate early was not shown.

## Biscuit Hill (Joe, senior technical artist at Unity, 25 年经验 / 25 years' experience)

- A mouse living in a biscuit tin crosses a Victorian mansion to find ingredients for its sick family; cannot beat the cook or outrun pets; hides under furniture or rings the servant bell to lure the cook away.
- Joe cast himself as creative director and the AI as technical director (让 AI 担任技术总监); Spark proposed ideas he had not thought of.
- First two days only greyboxing: jump height, reach, safe hiding spots and human-to-mouse scale.
- Custom lens distortion when switching to the mouse view, ACES grading; chandeliers and tableware from the asset store, some models AI-generated, music written by Joe.

## Article's takeaway

- A/B test before scaling content: version A sends any same-type set, version B shows live points per trip; watch whether players pause at the third cup to look for a fourth. If nobody pauses, change the rule before building dozens of levels and art sets.
- For teams in China without Spark: placeholders, a score counter and one fixed level layout in an existing project are enough for the same validation.
