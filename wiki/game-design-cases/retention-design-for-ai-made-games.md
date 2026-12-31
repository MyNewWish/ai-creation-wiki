# Retention design for AI-made casual games

> Sources: KKLeoAI (WeChat), "AI做游戏最大的骗局：做出来了，却没人愿意玩", 2026-12-17
> Raw: [2026-12-17-ai-games-made-but-nobody-plays-retention](../../raw/game-design-cases/2026-12-17-ai-games-made-but-nobody-plays-retention.md)
> Updated: 2026-12-31

## Overview

A solo developer who has shipped many AI-built games (match-3, puzzles, runners, 3D adventure, multiplayer) reports the same failure each time: the game gets made, but players leave within minutes and never come back. More levels, better graphics, leaderboards and multiplayer did not help. The thesis: **AI solved game development, not game design.** A feature-complete game is not an experience-complete game. 1000 AI-generated levels can amount to one level repeated 1000 times.

The essay studies three long-lived casual hits to find what solo AI developers miss, then turns the lessons into a retention model and an infrastructure plan.

## What AI builds vs what studios design

| An AI build tends to add… | A mature studio asks… |
|---|---|
| 1000 levels | What does each level feel like? |
| 10 power-ups | When does a player use each one? |
| A leaderboard | Why would players want to compete? |
| A daily check-in | Why would players come back? |
| Ads | Will players accept watching ads? |
| More modes | Do players like the mode that exists? |

## Three case studies

**羊了个羊 (Sheep a Sheep): habit through time structure and social play.**
- **A daily appointment.** It went viral in 2022 with simple tap-only play. Its key move was a daily challenge instead of endless numbered levels: today's challenge → share the result → tomorrow's refresh. Linear levels give progress; a daily challenge gives a standing appointment.
- **Failure becomes social.** Winners share to show off, and losers share to see whether friends fail too. Regional leaderboards, skins and friend help make it social without any real-time multiplayer.
- **Virality is not retention.** Extreme difficulty created one viral moment. Years of retention need daily content, themes and habit.

**浪漫餐厅 (Gossip Harbor): one simple action, a deep meta game.**
- **Nested goals.** Merging two items into a better one feeds a chain of goals on rising time scales: order (minutes) → restaurant decor (days) → story chapters (ongoing) → collection album (weeks to months). The article calls this the Meta Game: long-term growth systems outside the core loop. A visible, player-built space ties short sessions to lasting value.
- **LiveOps.** Per AppMagic research published in 2025, it runs dozens of events per month (每月数十项). They come from recombining existing mechanics through themes, tasks, rewards, timing and numbers, not from inventing new gameplay. As the article puts it, good long-running games keep creating new reasons to play the same gameplay: 「不断创造玩同一个玩法的新理由」.

**Royal Match (Dream Games): polish and industrial content.**
- **Feel compounds.** Dream Games did not invent match-3; it polished every detail. Animation timing, sound and particles on every swap add up over hundreds of actions a day, which is why AI games look fine in screenshots but feel like demos.
- **Paced difficulty.** It alternates challenge with relief instead of rising in a straight line. Per Sensor Tower research from 2023, it shipped about 100 levels every two weeks, backed by a content and validation pipeline.
- **Every clear does several jobs.** It also earns castle-building stars and advances events, team contests and collections.

## Paid acquisition is fuelled by retention

Both commercial games buy users heavily. Per a Sensor Tower 2023 report, about 61.5% of Royal Match's users came from paid acquisition (historical, not current). They can keep buying because each retained user is worth more (lifetime value, LTV).

The article illustrates this with hypothetical numbers for 1000 new users:
- **Low-retention game:** 15% return on day 1, 3% on day 7, 0.5% on day 30, leaving 5 people.
- **High-retention game:** 40%, 20% and 10%, leaving 100.

In the article's words, paid acquisition decides how fast a game runs and retention decides how far: 「买量决定一款游戏能够跑多快，留存决定它能够跑多远」.

## Why AI games peak at launch

1. **No long-term player assets:** no home, collection, character or unfinished goal to come back to.
2. **Level count is not content.** New mechanics and strategies are.
3. **Monetising too early:** ads before players care, on failure, on success, even after idling.
4. **Treating online features as a cure-all.** Two bored players are still bored.
5. **No LiveOps.** The developer moves on to the next game, with no drop-off analysis and no event updates. "开发完成，被错误地当成了产品完成" (finishing development is mistaken for finishing the product).

## The four-layer retention pyramid

1. **Instant feedback:** the feel of each action, each clear or merge, the sound.
2. **Daily goals:** orders, tasks, a daily challenge.
3. **Mid-term goals:** events, chapters, collections.
4. **Long-term:** assets, identity, emotional connection.

Most AI games build only layer 1, and often leave it unpolished before bolting on check-ins and shops. Retention systems can't replace the core experience.

## The proposed fix: a solo developer's LiveOps stack

The author would rebuild their mini-game 《串了个花》 as the player's own flower shop. You grow flowers, merge bouquets, serve customers, decorate and unlock stories, with milestones at days 1, 3, 7, 14 and 30. It is an untested concept.

More broadly, they argue AI's real opportunity for solo developers is running games, not generating more of them. Their stack has five layers:
- **Games:** puzzle, management, social.
- **Unified SDK:** accounts, cloud saves, ads, analytics.
- **LiveOps platform:** event calendar, daily levels, rewards, user segments, remote config, A/B tests, economy, leaderboards.
- **AI content production:** levels, art, story, events, automated tests.
- **Analytics:** D1, D7 and D30 retention, LTV, ROAS.

Closing advice: "先让100个人愿意持续玩，再考虑如何获得100万用户" (first get 100 people to keep playing, then think about a million). Make one game people play for 365 days rather than 100 they play for three minutes.

## See Also

- [Dirt Town](dirt-town.md), retention through simulation depth and creator tools
- [Viral AI-made web games](../ai-game-creation/viral-ai-made-web-games-2026.md), launch spikes the essay warns about
- [Kidult Games' six-agent Unity workflow](../ai-game-creation/kidult-games-six-agent-unity-workflow.md), which also keeps "is it fun" for the human
- [Claude Code Game Studios](../ai-game-creation/claude-code-game-studios.md), whose agent roster includes live-ops, economy and analytics roles
- [Unity Spark](../ai-game-creation/unity-spark.md), with an A/B test idea for validating a reward rule before scaling content
- [Century Games' casual horse racing](century-games-casual-horse-racing.md), how a big publisher funds the failures
- [Roblox Build](../ai-game-creation/roblox-build.md), a million games a day and most unplayed
- [Where a solo AI-made game earns money](four-platforms-for-solo-ai-games.md), platform shares, fees and tax for WeChat, Steam, App Store and Poki/CrazyGames
- [Don't generate the whole game first: an eight-stage AI game workflow](../ai-game-creation/eight-stage-ai-game-workflow.md), vertical slice before scale
- [AAAWorld](../ai-game-creation/aaaworld.md): playability drives human ratings of AI-made games more than visuals
- [《沙威玛传奇》 Shawarma Legend](shawarma-legend.md)
- [Casual-game mechanic mashups (一周游语 Vol.168)](casual-mechanic-mashups-late-2026.md)
- [mini-browser-games](../ai-game-creation/mini-browser-games.md): rating standard that demotes samey AI-padded levels
- [《沙堡 / Sandcastle》](sandcastle.md): no-fail sandbox kept tense by erosion; collectibles unlock beaches
- [Why some AI-made Steam games sell](ai-made-steam-games-that-sell.md): three 76–83% positive cases and four rules
- [The other half of an AI-game jackpot](ai-game-survivorship-and-distribution.md): survivorship, ad-driven distribution, and what made the Korean student's hit work
- [Overseas new mobile games to watch, No.4](overseas-new-mobile-games-no4.md): 17 prototypes (Probably Stolen, BidKing, Match Around…) and the lesson in each
- [《异环星球》](yihuan-planet.md): factory + bug-defence mini-program game; a two-mode turret unit, slot-free emergency resupply, staged base collapse
- [2026's indie hits and the funnel behind them](indie-hits-2026-funnel.md): four indies in the top ten of 2026 sales estimates, against 30244 new Steam games
- [清智创游 and 陶泥工坊](../ai-game-creation/qingzhi-chuangyou-taoni-workshop.md): one-shot as poison; AI-native game margins; Art + Coding agents; creator MCN
- [Ten hit Chinese mini-game mechanics](ten-hit-mini-game-mechanics.md): 7-slot tray, 11-level merge ladder, 5 holding holes and other fixed values from ten Douyin/WeChat hits
- [Gamma Data 2027 China game trends](../ai-industry/gamma-data-2027-china-game-trends.md): 67.04% mostly play old games; tired players switch to in-game casual activities
- [RimWorld's AI storytellers](rimworld-ai-storyteller.md): a state-reading event director that makes unscripted drama from cheap visuals
- [The 20-minute prototype vs the five-year game](../ai-game-creation/twenty-minute-prototype-vs-five-year-game.md): includes four playtest rules (don't explain, don't intervene, find sticking points, one change at a time)
- [PaperRoute](paperroute.md): subscribers as a weekly health bar, S–C daily grades, perfect days grow tomorrow's route
- [The 2027 game glut](ai-game-supply-glut-2027.md): Next Fest entrants doubled to 7240 in eight months; judgement, game feel and distribution matter more than building
