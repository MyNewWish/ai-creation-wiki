# Century Games (点点互动): mass-testing casual games and the real hit rate

> Sources: DennisLook (WeChat), "点点互动也来抢休闲小游戏饭碗了？一口气测7款 Sort 新游", 2026-12-09
> Raw: [2026-12-09-century-games-sort-tests-and-hit-rate](../../raw/game-design-cases/2026-12-09-century-games-sort-tests-and-hit-rate.md)
> Updated: 2026-12-22

## Overview

Century Games (点点互动) is the world's second-largest publisher, built on the strategy (SLG) hits *Whiteout Survival* and *Kingshot*. In 2026 it began testing casual games at the pace of a small studio. It tested 18+ new games overseas by November, including at least 7 Sort, Screw and Jam puzzles, a genre where it had released none before. Meanwhile Dream Games, King and Microfun barely launched anything.

The article explains how Century Games does it and estimates how often a big publisher actually lands a hit. The answer, 3%–5% per greenlit project, is a useful benchmark for anyone shipping games quickly with AI.

## The Merge-2 proof

- **A crowded genre with few winners.** AppMagic counts 661 new Merge-2 games worldwide in 2026, of which only 11 passed US$1M (100 万美元) in cumulative revenue. Century Games released 6 and owns 3 of those 11.
- ***Tasty Travels: Merge Game*** passed US$32M (3200 万美元) in monthly revenue in 2026 年 10 月.

The article credits three SLG habits carried into casual:
1. **Patience funded by cash flow.** *Tasty Travels* stayed flat for a year while the team tuned numbers, then scaled hard in early 2025. Most small teams would have cut it within three months.
2. **A reused ad formula.** It borrowed *Whiteout Survival*'s high-CTR "fruit merge" side-game ads to pull broad audiences, with mature monetisation behind them.
3. **A 10-year horizon.** SLG explodes and then decays. Casual games ramp slowly but rarely collapse, and over 10 to 15 years a top casual title may out-earn SLG. Merge-2's number tuning and resource management sit closest to SLG, which is why that genre came first.

## Internal horse racing

- **Parallel variants.** Once a core mechanic looks promising, the same base ships in several themes and art styles at once:
  - Merge-2: *Just Desserts*, *Hotel Legacy*, *Family Farm Merge* and *Frozen Manor*
  - SLG: cartoon *Kingshot* against realistic medieval *Lordrush*
  - Screw puzzles: a hardcore version against a zen version
- **Resources follow the data.** Whichever variant's numbers come in first gets the UA budget and developers.
- **Short tests with hard stop-losses.** Even *Truck Star*, a match-3 with tens of millions of downloads, had its ad spend stopped in 2026 年 7 月 once its ROI was judged capped below Merge-2 and SLG.

## The real hit rate (the author's estimate)

| Layer | Rate | Basis |
|---|---|---|
| Reuse phase (proven framework) | 50% | 3 hits from 6 Merge-2 games |
| Visible, all store-listed projects 2018–2026 | about 10%–15% | 4 match-3 flops before *Truck Star*, 3 Merge-2 flops before *Tasty Travels*, many dead puzzle titles under 5000 monthly downloads |
| Overall, including projects killed before launch | about 3%–5% | 10%–15% ÷ 3–5 hidden kills per soft launch |

**Hidden attrition.** Industry outlet DoF reported that before *Whiteout Survival*, Century Games quietly built and tested 20+ 4X/strategy projects, though public data shows only one earlier SLG. Each project passes three gates: approval, a CPI/CTR ad test, then core retention.

## What it means for small and AI-assisted teams

- **The edge is affordable failure.** SLG cash pays for the roughly 95% of projects that fail. Strict horse racing and cold stop-losses turn a 3%–5% event into steady yearly hits.
- **Small teams must specialise.** They can't afford repeated failure, so they bet on one extreme strength or a niche, as [Dirt Town](dirt-town.md) and [Defilade](defilade.md) did. The window shrinks as giants mass-test casual genres.
- **AI changes the cost, not the odds.** AI tools cut the cost of each attempt, which makes this portfolio approach reachable for smaller teams. The odds per attempt stay low, and the test pipeline (ad tests, retention gates, kill criteria) matters as much as build speed.

The article closes by promoting the author's open-source "创意决策系统" (auguraos.com).

## See Also

- [Retention design for AI-made casual games](retention-design-for-ai-made-games.md), on Royal Match, Gossip Harbor and LiveOps
- [Dirt Town](dirt-town.md)
- [Defilade](defilade.md)
- [Water Sort Puzzle (Evgeny-/water-sort)](../open-source-games/water-sort.md), an open-source water-sort game whose difficulty is measured by a solver
- [Casual-game mechanic mashups (一周游语 Vol.168)](casual-mechanic-mashups-late-2026.md): seven new Jam/Loop/Sort/Smash Fest-like hybrids reviewed
- [Overseas new mobile games to watch, No.4](overseas-new-mobile-games-no4.md): 17 prototypes (Probably Stolen, BidKing, Match Around…) and the lesson in each
