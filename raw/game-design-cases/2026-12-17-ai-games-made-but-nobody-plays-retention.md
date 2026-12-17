# AI做游戏最大的骗局：做出来了，却没人愿意玩

> Source: https://mp.weixin.qq.com/s/4akUBkVpxxmKjH166t7JNA (WeChat article by KKLeoAI)
> Collected: 2026-12-17
> Published: 2026-12-17

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English (names, numbers and dates verbatim), plus a few short quotes. Read the original at the source link above.

## Thesis

- The author (a backend developer) has used AI to build match-3, puzzle, runner, 3D adventure and multiplayer games, also trying Blender, Three.js and Unity. AI made building fast, but after launch players left within minutes and never returned; more levels, better graphics, leaderboards and multiplayer did not fix it.
- "AI解决了游戏开发，却没有解决游戏设计" — AI solved game development, not game design. Feature-complete is not experience-complete: an AI match-3 can have 1000个关卡 (1000 levels) that are really one level repeated 1000 times.
- Table contrast (AI-dev focus → mature studio focus): 1000 levels → each level's experience; 10 power-ups → when to use them; leaderboard → why players compete; daily check-in → why players return; ads → whether players accept ads; more modes → whether players like the current one.

## 羊了个羊 (Sheep a Sheep)

- Went viral in 2022 with simple graphics and tap-only play; still has users years later.
- Redefined time structure: daily challenge instead of endless levels (today's challenge → share result → refresh tomorrow). Linear levels give progress; daily mode gives "a continuously renewed appointment".
- Turns personal failure into social talk: winners share to prove skill, losers share to see if friends fail too; regional leaderboards, sheep skins, friend help. Social without real-time multiplayer servers.
- High difficulty can create one viral event but not years of retention; long-term needs daily content, theme updates and habit.

## 浪漫餐厅 (Gossip Harbor)

- Core: merge two identical items into a higher one, fulfil customer orders.
- One action serves nested goals: merge (seconds of satisfaction) → order (minutes) → decorate restaurant (days) → unlock story (ongoing emotional pull) → collection album (weeks to months). This is the Meta Game: long-term growth systems outside the core loop.
- Visible, player-built spaces (decor, homes, pets, farms) give short sessions long-term value.
- LiveOps: limited-time events, card collections, co-op challenges, holiday themes, new story. Per AppMagic research published in 2025, its event volume reaches 每月数十项 (dozens per month), built by recombining existing mechanics via theme, tasks, rewards, timing and numbers.
- Quote: "优秀的长线游戏，不是不断发明新的玩法，而是不断创造玩同一个玩法的新理由。"

## Royal Match (Dream Games, Turkey)

- Did not invent match-3 (after Candy Crush Saga, Gardenscapes, Homescapes); polished every detail.
- Game feel: animation timing, sound, particles on every swap and blast; across hundreds of actions a day these gaps compound. This is why AI games look fine in screenshots but feel like a demo.
- Difficulty alternates challenge and relief rather than rising linearly (the article's chart is illustrative, not real data). Per Sensor Tower 2023 historical research, Royal Match produced about 100 levels every two weeks (每两周更新约100个关卡), backed by a content production and validation pipeline.
- Each clear also yields stars for castle building and advances events, team contests and collections.

## User acquisition and LTV

- Both Gossip Harbor and Royal Match are major ad buyers (Royal Match: king-in-danger rescue ads; Gossip Harbor: family drama ads).
- Per a Sensor Tower 2023 historical report, Royal Match's paid acquisition share was about 61.5% (other channels 38.5%); historical, not current.
- They can keep buying because of LTV. Hypothetical 1000 new users per day: low-retention game D1 15%, D7 3%, D30 0.5% (5 people left); high-retention game D1 40%, D7 20%, D30 10% (100 people). Assumed numbers, not these games' real retention.
- Quote: "买量决定一款游戏能够跑多快，留存决定它能够跑多远。"

## Why AI games peak at launch (author's own games)

1. No long-term player assets (no home, collection, character or unfinished goal).
2. Level count is not content count.
3. Monetising too early (interstitials before interest; ads on fail, on clear, even after idling).
4. Treating online features as a retention cure-all.
5. No real LiveOps: developers move to the next game; no behaviour analysis, level drop-off analysis or event updates. "开发完成，被错误地当成了产品完成。"

## Four-layer retention pyramid

- Bottom: instant feedback (action, clearing, merging, sound). Daily goals (orders, tasks, daily challenge). Mid-term goals (events, chapters, collections). Top: long-term assets, identity and emotional connection.
- Many AI games only build the first layer, sometimes not even polished, before adding check-ins, shops and leaderboards. Retention systems cannot replace the core experience.

## Redesign idea and infrastructure

- The author's earlier mini-game 《串了个花》 would be reimagined as the player's own flower shop: plant, merge bouquets, serve customers, decorate, unlock stories (day 1 shabby shop, day 3 first window, day 7 opening, day 14 wedding order, day 30 a garden). Only a concept, to be validated with a small launch and real data.
- Proposed solo-dev LiveOps stack: games → unified game SDK (accounts, cloud save, ads, analytics) → LiveOps platform (event calendar, daily levels, task rewards, user segments, remote config, A/B tests, economy, social leaderboards) → AI content production (levels, art, story, events, automated tests) → analytics (D1, D7, D30, LTV, ROAS).
- Closing: "先让100个人愿意持续玩，再考虑如何获得100万用户。" Better one game played for 365 days than 100 games played for three minutes.
