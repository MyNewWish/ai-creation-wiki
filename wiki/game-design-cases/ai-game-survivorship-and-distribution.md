# The other half of an AI-game jackpot: survivorship and distribution

> Sources: 云端资源仓 (WeChat), "那个用AI做游戏赚了788万的大学生的成功，其实你只看到了一半", 2026-12-14
> Raw: [2026-12-14-ai-game-millionaire-student-other-half](../../raw/game-design-cases/2026-12-14-ai-game-millionaire-student-other-half.md); [2026-12-18-four-platforms-solo-ai-game-money-ledger](../../raw/game-design-cases/2026-12-18-four-platforms-solo-ai-game-money-ledger.md) (comparison figures only)
> Updated: 2026-12-31

## Overview

The story that went viral: a Korean university student who cannot code made a game **entirely with AI**, art and sound included. It took a 300块 subscription and 13 months. The game sold **21万 copies in three weeks**, for about **118万美元** (788万 yuan) before refunds and taxes.

This essay argues you saw only the half that survived. It sets the jackpot against the denominator, and against what actually made that one game work.

The essay does not name the game. Its description matches **《Slotbound》**, the Korean solo AI-made Steam game noted in [Four platforms for solo AI games](four-platforms-for-solo-ai-games.md) and probably the 《转运军团》 of [Why some AI-made Steam games sell](ai-made-steam-games-that-sell.md). That identification is the wiki's inference, not the source's.

## The denominator

- **WeChat mini games**, per Tencent's May 2026 developer conference:
  - over 5亿 monthly and 1亿 daily actives;
  - over 50万 developers;
  - 300 games with quarterly revenue over 千万 (10 million yuan).

  That is about **0.06%**, even counting one game per developer.
- **Steam 2025:**
  - 20282 games released, median revenue 347美元;
  - at least a third earned under 100美元, so they did not recover the listing fee;
  - the top 15 new releases took a third of all new-release revenue, more than the bottom 90% (about 13500 games) combined.

  [Four platforms for solo AI games](four-platforms-for-solo-ai-games.md) cites different trackers (about 20,558 releases and a median of 1,100 到 3,500 美元 for reviewed paid indies), so treat any single median loosely.

## Why ideas alone don't win (mini games)

WeChat mini-game product director 李卿 says players don't choose what they see; **ad delivery rules** do. Creative click-through rate, first-day payback and ROI models decide what gets pushed. The rules reward **certainty, not novelty**, so a proven mechanic is quickly cloned: more products every year, but less real choice for players.

The essay's conclusion is that **user acquisition and ad creatives**, not code, are the core skills, and they are exactly what technical builders lack.

## AI lowers the bar for everyone

- One person can ship a launchable build in two weeks, cutting labour cost by about 90%. So supply explodes, and **the cost of being seen rises**.
- **Games are not short dramas.** Tencent notes that AI short dramas produce hits regularly, while AI mini games still have no breakout. A drama is one-way content that plays once generated. A game is a long chain: programming, art, design, testing, deployment, user acquisition, listing and compliance. AI speeds up single links, not the chain.
- **The industry is wary.** Valve is studying how to handle "AI slop". In a GDC 2026 report, 40% of developers use generative AI, but 55% think it has hurt the industry.

## What actually made the student's game work

1. **Category.** It is a light roguelite with strategic deckbuilding and a touch of idle. It avoided the most crowded genres (tower defence, match-3), and idle is one of the few categories small teams can make with good returns.
2. **Marketing before launch.**
   - Development was posted on social media from the demo stage.
   - It placed **2nd in the August 2026 Steam Next Fest** and passed **10万 wishlists** in September.
   - For comparison, games with 2.5万 wishlists convert at a median of only 0.15倍 in week one. Plan the run-up half a year ahead.

AI solved the technical bar; it did not solve **exposure**, which is the real line between life and death.

## Advice

- Don't make mini games your main track. They have the lowest bar, so they are the most crowded, and results are boom or zero.
- Even with traffic, a solo business survives on how many people will pay for your expertise, not how many see you.
- These match the rules in [Why some AI-made Steam games sell](ai-made-steam-games-that-sell.md) (small closed loop, consistent art, a demo first) and the distribution-first view in [retention design for AI-made games](retention-design-for-ai-made-games.md).

## See Also

- [Four platforms for solo AI games](four-platforms-for-solo-ai-games.md)
- [Why some AI-made Steam games sell](ai-made-steam-games-that-sell.md)
- [Defilade](defilade.md)
- [Retention design for AI-made games](retention-design-for-ai-made-games.md)
- [Web game monetization platforms](web-game-monetization-platforms.md)
- [Overseas new mobile games to watch, No.4](overseas-new-mobile-games-no4.md): 17 prototypes (Probably Stolen, BidKing, Match Around…) and the lesson in each
- [Taking a Chinese game overseas: six decision checklists](game-overseas-publishing-checklists.md): partners, channel models, markets, compliance (IARC, GRAC, Vietnam licence, Saudi data), payment
- [The one-person creative business](../content-tools/one-person-creative-business.md): Dan Koe's 2027 thesis, the business case behind solo AI content pipelines
- [2026's indie hits and the funnel behind them](indie-hits-2026-funnel.md): four indies in the top ten of 2026 sales estimates, against 30244 new Steam games
- [Megabonk](megabonk.md): Dani's secret alt-account hit; zero followers → Next Fest → Twitch, 400万 copies
- [清智创游 and 陶泥工坊](../ai-game-creation/qingzhi-chuangyou-taoni-workshop.md): one-shot as poison; AI-native game margins; Art + Coding agents; creator MCN
- [26 genres for solo AI game devs](ai-game-genre-matrix.md): which genres a solo dev can make and sell
- [Releasing on Steam: the Steam Direct gates](steam-direct-release-gates.md): identity check now via Sumsub, $100 fee, 21-day wait, two-week Coming Soon page, manual review
- [The 2027 game glut](ai-game-supply-glut-2027.md): Next Fest entrants doubled to 7240 in eight months; judgement, game feel and distribution matter more than building
