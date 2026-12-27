# Which game to make alone with AI: 26 genres on an easy-to-make × easy-to-sell matrix

> Sources: AI的岔路口 (WeChat), "一个人用AI做游戏，26种玩法怎么选", 2026-12-26; AI的岔路口 (WeChat), "一个人用AI做游戏，哪种最有机会卖出去？", 2026-12-27
> Raw: [2026-12-26-26-game-genres-for-solo-ai-devs](../../raw/game-design-cases/2026-12-26-26-game-genres-for-solo-ai-devs.md); [2026-12-27-which-ai-solo-game-genres-sell](../../raw/game-design-cases/2026-12-27-which-ai-solo-game-genres-sell.md)
> Updated: 2026-12-27

## The matrix

A chart sorts 26 genres by two questions: **can one person with AI get a playable demo quickly** (vertical), and **will it sell** (horizontal). The placements are the author's opinion.

| | Hard to sell | Sells |
|---|---|---|
| **Easy to make** | Snake, AI Text RPG, Flappy clone, 2048 & Brick, blank 3D endless runner, reskinned Match-3 | Anomaly Horror, Meme Game, Deckbuilder, Idle Clicker, Survivor-like, AI Detective |
| **Hard to make** | Fighting, Infinite AI Story, Realistic Racing, AAA open world, hardcore physics sim, Tactical FPS, MMORPG | Farming Sim, Souls-like, Factory Sim, Sandbox Survival, Co-op Party, Puzzle Box, Metroidvania |

## One example per quadrant

- **Easy, doesn't sell: Nudge 2048.** It mashes 2048 with a brick breaker, and its Google Play downloads were still in the "10+" tier. AI makes it fast, but why would players pick your version?
- **Easy, sells: Balatro.** Poker plus roguelike, with card combinations that keep you playing "one more run". It was profitable within an hour of launch and passed 5 million copies by January 2025. Simple to build doesn't mean simple to *design*: the depth is in the combinations.
- **Hard, doesn't pay: AI Dungeon.** The infinite-story idea sounds genius, but the first version cost about US$10,000 a day to run and the hosting university shut it down after three days. Most games worry about players leaving; this one had to worry about players staying, because every turn costs inference.
- **Hard, pays: Monument Valley 2.** About US$10.4 million in its first year, but development cost about US$2.26 million and marketing US$516,000. A simple-looking game isn't cheap.

## How to use it

- **Solo with a month:** aim for the top-right. Pick a genre where **systems and combinations** create the replay value, such as deckbuilders, survivor-likes and idle games, rather than content volume or precise feel.
- **Avoid the per-turn inference trap.** The infinite-AI-story genre sits bottom-left for a reason; see [清智创游](../ai-game-creation/qingzhi-chuangyou-taoni-workshop.md) on the same economics.
- **Easy isn't enough.** The top-left is crowded with clones; a twist alone won't win downloads without distribution. See [indie-hits funnel](indie-hits-2026-funnel.md) and [AI game survivorship and distribution](ai-game-survivorship-and-distribution.md).
- **Bottom-right needs a team or a long runway.** That includes [Megabonk](megabonk.md)-style polish and feel. [Grinmoon](grinmoon.md) shows how hard fighting-game motion is even with 54 agents.

## Reality check: what the sales data says

A follow-up from the same account tested the chart against public sales figures and Steam statistics. Its verdict: the chart is **roughly right about how hard a demo is**, but **misleading about what sells**. The figures below are as the article reports them.

**Hook: Slotbound.** Korean solo developer Min Kim's tower-defence game grossed about 133 万美元 in its first Steam week (about 118 万美元 after refunds and taxes), with code almost entirely written by AI. Yet the one-line idea took **eight months to reach a public demo**.

**Trap 1: survivorship in "hard to make, sells".** The famous hits hide the denominator. Chris Zukowski counted 2025 Steam indie releases that reached 1,000 reviews:

| Genre | Reached 1,000 reviews |
|---|---|
| Farming | 8.33% (5 of 60) |
| Roguelike deckbuilder | 5.19% (11 of 212) |
| Idle | 2.80% (27 of 965) |
| Metroidvania | 1.12% (3 of 269) |
| Soulslike | 0.88% (3 of 340) |

A years-long souls-like bet most likely lands among the 337 nobody heard of. Even in the "easy, sells" group, hits like Megabonk (100 万 in two weeks) or Banana's collectible-drop gimmick aren't something a clone can copy.

**Trap 2: reskins.** In one day of 2014-02, 95 of 293 new iOS games imitated Flappy Bird. With AI, a reskinned match-3 takes half an hour, and the store is even more crowded.

**Two sums to do before choosing:**
1. **Is AI used at development time or at runtime?** AI Dungeon's runtime model calls cost about 1 万美元 a day. By contrast, *Exit 8* (one looping corridor with anomalies) took one person about half a year of prototyping and three months of development, and sold over 300 万 copies. AI was a one-off development cost, with no API bill per play.
2. **If AI is the core loop, does the interaction have a goal?** An AI interrogation mystery (*Uncover the Smoking Gun*) locks the model inside case files and evidence, and players pay to solve it. Free-form AI role-play drifts, and players rarely pay for aimless chat.

**Multiplayer can't fix cold start.** Spectre Divide drew about 40 万 players and still shut down in 2025-03. New World is closing, and 2XKO stops new content at the end of 2026.

**Revised advice:**

| Direction | Examples | Verdict |
|---|---|---|
| Tiny space, strong idea | Anomaly horror, survivor-likes, deckbuilders | Try first: cheap to build, no runtime API cost |
| Goal-driven AI interaction | AI interrogation mystery | Do it, but budget the API bill |
| Content- and feel-heavy | Farming, metroidvania, souls-like | Only with years of patience |
| Reskins and multiplayer competitive | Reskinned match-3, pure chat RPG, online shooters | Avoid |

The author's weekend pick: an *Exit 8*-style game squeezed into one lift or corridor. AI builds the loop switch and a dozen subtle anomalies; friends playtest it, and only then do you decide whether to spend Slotbound-length months polishing.

## See Also

- [This year's indie hits and the funnel behind them](indie-hits-2026-funnel.md)
- [AI game survivorship and distribution](ai-game-survivorship-and-distribution.md)
- [Retention design for AI-made games](retention-design-for-ai-made-games.md)
- [清智创游 and 陶泥工坊](../ai-game-creation/qingzhi-chuangyou-taoni-workshop.md)
- [Grinmoon](grinmoon.md)
- [Four platforms for solo AI games](four-platforms-for-solo-ai-games.md): where solo AI games are published, incl. Slotbound
- [Ten hit Chinese mini-game mechanics](ten-hit-mini-game-mechanics.md): 7-slot tray, 11-level merge ladder, 5 holding holes and other fixed values from ten Douyin/WeChat hits
- [RimWorld's AI storytellers](rimworld-ai-storyteller.md): a state-reading event director that makes unscripted drama from cheap visuals
