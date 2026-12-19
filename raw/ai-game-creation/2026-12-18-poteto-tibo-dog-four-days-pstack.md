# Poteto 4 天做出 201 万人围观的爆款游戏，她 80% 的时间都在玩

> Source: https://mp.weixin.qq.com/s/msnQrK636D_Gweu0FVp0Hw (WeChat article by EchoVerse 回响宇宙)
> Collected: 2026-12-18
> Published: 2026-12-18

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English (names and numbers verbatim), plus a few short quotes. Read the original at the source link above.

## Facts stated by the article

- In 4 天 a web game was made that over 201 万 people viewed, merging about 1,150 个 PR, with no CI server — every check ran by AI agents before merging. Asked how much effort it took, the developer said: 「我 80% 的时间都在试玩。」
- Developer: Lauren Tan (handle poteto), formerly on the React Compiler core team, now building Grok Bot at xAI. The article draws on her 14 behind-the-scenes points, an earlier talk and the docs of her open-source skill pack pstack.
- The game, tibo.dog: playable directly inside an X (Twitter) post card or full screen. Vampire Survivors-like: you play Tibo with up to three dogs and auto-firing potato weapons, surviving 20 分钟 of zombie waves.
- Performance target: 500 enemies on screen at a steady 60 fps on a mid-range phone. First load about 124 KB compressed, with no external asset files: music and SFX are synthesized in the browser by a Game Boy-style chip; pixel art is drawn in code with a shared palette, packed at build time.
- Content: intro story mode, four difficulties from easy to nightmare, multiple languages (17 种语言 after launch), a localized results share image generated per run.
- Timeline: 10 月 27 日 evening bought a domain; 10 月 28 日 9 pm first commit, authored by cursoragent and poteto; focused work started Friday 10 月 30 日 evening; launched 11 月 1 日; on 11 月 2 日 plays neared 10 万局 and she added 17 languages and rebalanced difficulty.
- Loop: (1) she plays and finds what feels wrong; (2) dumps a pile of feedback on her Grok Bot; (3) the Bot directs AI agents in Cursor to change code and open PRs; (4) agents run all checks and merge only on pass.
- Her September talk "I shipped 2000 (good) PRs last month": the human is the bottleneck; trust comes from letting AI prove it is right. Inverted pyramid for corrections, highest leverage first: codebase (architecture, strict types, clear boundaries — AI copies existing patterns, so make the easy way the correct way); static analysis (lint, type checks, tests, formal verification); prose (docs, Agent Skills — as little as possible); human review last.
- Structure rules in tibo.dog: per-frame/per-tick code must live in files ending .hot.ts, with a lint rule forbidding allocation there (no object literals, closures, new) to avoid GC stutter. Most of the engine is her own: Three.js only renders; simulation, post-processing and audio synthesis are custom. A lint rule bans code comments — if code needs explaining, rename or add a test; she says AI uses comments to excuse temporary patches, which then spread as the AI imitates them.
- Every bug found → the Bot writes a targeted lint rule so it cannot recur (pstack's /correct skill does this, fixing at architecture, types, lint, tests in that order).
- TLA+ formal verification skills for each major system (intro story, cutscenes, pause menu, level-up card choice as state machines). The intro state machine diagram shows 11 real bugs found by TLA+, e.g. the 8 秒 auto-pick countdown cutting off tutorial dialogue, and auto-pick firing while the tab was in the background. Limitation she admits: the spec and code can drift; AI usually syncs both, but nothing enforces it.
- Deterministic simulation with server-side replay to verify high scores (old replays kept backward-compatible); bundle-size budget of about 124 KB fails the build when exceeded; headless bots play many runs to tune difficulty by real survival rates per level.
- pstack: free and open-source, installable in Cursor (/add-plugin pstack) and Claude Code (/plugin marketplace add cursor/plugins, /plugin install pstack@cursor-plugins). /setup-pstack picks models and reasoning budget, then offers /create-verification-skill (teach the agent to drive your app like a user — the guide calls it the best-value step) and /create-formal-verification-skill (for state machines, retries, concurrency).
- /poteto-mode picks one of 23 套 built-in workflows, turns the steps into a todo list and shows evidence at the end. Prompt guidance (per the pstack guide, not her words): at most five things — goal, a pass/fail completion condition, the evidence you want, known clues, real constraints; never write how to do it or your guessed cause.
- Habits: have it restate the problem (/in-your-own-words or /sharpen); "continue" vs "new task"; run /correct the second time you correct the same mistake; for overnight runs state goal, completion condition, permissions and what to do when stuck ("work four hours" is not a completion condition), plus "show me your work". Original wording: 「“做四个小时”不算完成条件」.
- On 11 月 3 日 she posted that adversarial multi-agent review is mostly wasted tokens; she turned down pstack's interrogate skill and may remove it. Reviewers lack business context and nitpick; the coding agent accepts everything and overfits the PR. She now bets on empirical verification and formal verification.
- Closing quote replying to a commenter: 「never half ass anything.」
