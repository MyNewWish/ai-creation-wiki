# Why some AI-made Steam games sell: three cases and four rules

> Sources: 黑猫AI炼金工坊 (WeChat), "AI做游戏哪个好用，这3款爆火有原因", 2026-12-20
> Raw: [2026-12-20-three-ai-made-steam-games-that-sell](../../raw/game-design-cases/2026-12-20-three-ai-made-steam-games-that-sell.md)
> Updated: 2026-12-31

## Overview

In the two months before this post, many games billed as **fully AI-made** launched on Steam. Most drew one-sided negative reviews, but a few sold well and reviewed at **76% to 83%** positive. The post compares three hits with the reskinned games that were review-bombed and pulled. It concludes that the gap is not how expensive the model was. **Players do not dislike AI; they dislike half-finished products made to fill a quota.**

Figures come from the post and were not checked against Steam.

## The three cases

| Game | What it is | Result (per post) | What stood out |
|---|---|---|---|
| 《转运军团》 | pixel slot-machine auto-battler (老虎机自走棋) | 200,000 copies, 83% positive | made over one year by a creator with no prior background; strong feedback when a legendary is drawn |
| 《装备大师》 | loot action game, 50+ weapons, 4-player online co-op | 20,000+ players, 76% positive on a 30-day demo | forging system with pity protection; several hotfixes a day when online play lagged |
| CODEX MORTIS | roguelike built on a web stack plus shaders | 83% positive | animation written in code (shaders) instead of generated images |

## What decides a purchase, per the post

1. **The core gameplay loop decides life or death.**
2. **A consistent art style is the passing line.** Muddy, mismatched AI images fail it.
3. **A frequent-hotfix attitude pulls reviews up.**

Failures showed off with big worlds and forgot the gameplay; players refunded after five minutes. The hits started from a **small closed loop** inside a framework with clear rules (roguelike or cards), with the art locked to one palette or a bought asset pack.

Bottom line: AI speeds up images and code, but whether it is fun still needs a human to tune.

## Four rules for a first AI game

1. **Make a small closed loop first.** Pick roguelike or cards, not an open world.
2. **Lock the art.** Buy a ready-made pack or fix a colour palette.
3. **Use a plain-text engine.** The post names Godot, with screenshot-based regression tests, because an agent can read and edit its files.
4. **Release a free demo first.** Listen to feedback, and start over if it is not fun.

These match the wiki's longer workflows: a benchmark level before mass production ([eight-stage workflow](../ai-game-creation/eight-stage-ai-game-workflow.md)), and Godot as a text-first engine for agents ([Godogen](../ai-game-creation/godogen.md)).

## See Also

- [Defilade](defilade.md): a solo RTS that sold well despite AI-acceptance controversy
- [Retention design for AI-made games](retention-design-for-ai-made-games.md)
- [Don't generate the whole game first: eight-stage workflow](../ai-game-creation/eight-stage-ai-game-workflow.md)
- [Viral AI-made web games (late 2026)](../ai-game-creation/viral-ai-made-web-games-2026.md)
- [Four platforms for solo AI games](four-platforms-for-solo-ai-games.md)
- [The other half of an AI-game jackpot](ai-game-survivorship-and-distribution.md): survivorship, ad-driven distribution, and what made the Korean student's hit work
- [2026's indie hits and the funnel behind them](indie-hits-2026-funnel.md): four indies in the top ten of 2026 sales estimates, against 30244 new Steam games
- [Megabonk](megabonk.md): Dani's secret alt-account hit; zero followers → Next Fest → Twitch, 400万 copies
- [Releasing on Steam: the Steam Direct gates](steam-direct-release-gates.md): identity check now via Sumsub, $100 fee, 21-day wait, two-week Coming Soon page, manual review
- [The 2027 game glut](ai-game-supply-glut-2027.md): Next Fest entrants doubled to 7240 in eight months; judgement, game feel and distribution matter more than building
