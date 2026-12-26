# Which game to make alone with AI: 26 genres on an easy-to-make × easy-to-sell matrix

> Sources: AI的岔路口 (WeChat), "一个人用AI做游戏，26种玩法怎么选", 2026-12-26
> Raw: [2026-12-26-26-game-genres-for-solo-ai-devs](../../raw/game-design-cases/2026-12-26-26-game-genres-for-solo-ai-devs.md)
> Updated: 2026-12-26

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

## See Also

- [This year's indie hits and the funnel behind them](indie-hits-2026-funnel.md)
- [AI game survivorship and distribution](ai-game-survivorship-and-distribution.md)
- [Retention design for AI-made games](retention-design-for-ai-made-games.md)
- [清智创游 and 陶泥工坊](../ai-game-creation/qingzhi-chuangyou-taoni-workshop.md)
- [Grinmoon](grinmoon.md)
