# Roblox Build: one prompt, one game, a million a day

> Sources: 小塔 - 次元塔 (WeChat), "单日炸出100万款游戏，光一个名字就撞车964次：Roblox的AI造游梦，怎么先演成了灾难片？", 2026-12-16 (relaying Bloomberg, Offpath, CCUCheck and Roblox statements)
> Raw: [2026-12-16-roblox-build-one-million-games-a-day](../../raw/ai-game-creation/2026-12-16-roblox-build-one-million-games-a-day.md)
> Updated: 2026-12-17

## Overview

**Build** is Roblox's AI game maker. A player describes an idea in plain language, and AI agents produce the scene, assets, music and sound effects, animation, gameplay logic and thumbnail. The player can then playtest it, ask for changes, invite friends and publish in one click. Output is mainly 2D/2.5D for now. One example prompt, a pet shop inside a volcano, became *Volcano Pet Shop Tycoon* in about four minutes.

Build opened to eligible US players on 12 月 8 日. Within days it showed both sides of zero-cost game making: a flood of near-identical games, and too few players to go around.

## Rollout and economics

- **Alpha.** Build has been in public alpha since 2026 年 7 月 in Canada, New Zealand, Singapore, Serbia and Thailand. Before the US launch, over 1.3M players (130 万) had tried it and over 300K games (30 万) had been published. Per Bloomberg, **over 75% of early users had never made a game in Roblox Studio.**
- **Cost.** Between 9 月 18 日 and 12 月 7 日, a rework of Build's multi-agent system cut the cost per prompt by about 90%. That made the US launch affordable, and a global rollout is planned for 2027 年.
- **Age gates.** US players aged 9+ with age verification can create. Build games start out visible only to players 16+, and must pass the usual extra review to reach younger accounts.

## The flood

- **A million games in a day.** Players created over 1 million games (100 万) on Saturday 12 月 12 日, per Bloomberg. Bloomberg did not say how many were published or how many came from Build.
- **Clone titles.** Offpath counted 964 games called *Skybound Obby* created on 12 月 11 日 alone, with near-identical icons. It also found 5,217 *The Hollow House* and 4,624 *The Last Bell*, over an undisclosed period. No one has compared the code or gameplay of the clones.
- **Roblox's rebuttal.** Roblox says third-party counts mostly include private games ordinary users can't access. It calls its own published totals "significantly fewer" and the two title counts "much lower", but gave no corrected numbers.

## Supply outruns demand

- **Players aren't keeping up.** Per Offpath, game creation on Roblox rose 512% after 2026 年 9 月 1 日, while concurrent users rose only 8%. CCUCheck says the vast majority of AI-made games from the 12 月 12–13 weekend were never played, without giving the share or sample.
- **The TikTok of video games.** YouTuber KreekCraft (Forrest Waldron) calls the new Roblox "电子游戏版 TikTok": players sample a game briefly and swipe to the next.
- **Split community.** On Reddit, even an AI-sceptic tester admitted a playable game arrived in about five minutes. Critics fear low-quality floods will bury carefully made games, and threads have appeared on spotting AI games and on removing the feature.
- **Training worries.** On the developer forum, creators ask how to keep their work out of AI training. This is despite **over 80% of creators behind the top 100 games by playtime** already using AI tools, per Roblox's 2026 Q3 shareholder letter.

## How Roblox plans to cope

- **Discovery through recommendation.** The algorithm ranks games by long-term player engagement and gradually reduces exposure for low-engagement ones.
- **A ladder up.** Offpath founder Tim Elliott expects some newcomers, frustrated by Build's limits, to move on to Roblox Studio. The rough output will simply sink unplayed.

## Takeaways

- **Making a game has become cheap; getting it played has not.** When anyone can make a game in four minutes, attention, discovery and retention become the bottleneck. The same point runs through [Retention design for AI-made casual games](../game-design-cases/retention-design-for-ai-made-games.md).
- **Platform-scale prompt-to-game.** This is the platform-scale counterpart to Unity's [Unity Spark](unity-spark.md). Build ships to millions of players inside a platform that controls distribution. Spark is an editor-side tool for developers.

## See Also

- [Unity Spark](unity-spark.md)
- [Viral AI-made web games (late 2026)](viral-ai-made-web-games-2026.md), the hits that do break through
- [Century Games' casual horse racing](../game-design-cases/century-games-casual-horse-racing.md), hit rates when supply is abundant
- [AI game creation tools compared](ai-game-creation-tools-compared.md)
