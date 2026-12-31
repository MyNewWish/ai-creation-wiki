# Where a solo AI-made game earns money: WeChat, Steam, App Store or web portals

> Sources: AI的岔路口, 微信小游戏还是Steam？一人公司用AI做游戏，4个平台赚钱账本, 2026-12-18
> Raw: [2026-12-18-four-platforms-solo-ai-game-money-ledger](../../raw/game-design-cases/2026-12-18-four-platforms-solo-ai-game-money-ledger.md)
> Updated: 2026-12-31

## Overview

AI coding has made a playable small game cheap to build. The harder question for a one-person company (一人公司) is where to publish it to earn the first money.

This article is by a Chinese solo developer who launched two WeChat mini games with a personal ID and 30 块钱. It compares four platforms on entry cost, real revenue share, tax and the main bottleneck. The figures are the author's own checks for 2025–2026, from a mainland-China individual's point of view.

| Platform | Entry cost | Real share and tax | Scale and main bottleneck |
|---|---|---|---|
| WeChat mini games | 30 元 (up to 5 games) | Ads only for individuals; 50% withdrawable cash | Over 5 亿 monthly actives; free WeChat Search traffic; no in-app purchases for individuals; dual filing takes 13–37 工作日 |
| Steam | 100 美元 per game | 30% cut, plus US withholding of 10% with the treaty form (30% without) | Over 2 万 releases a year; 66% earn under 1000 dollars; no organic traffic, so you must build wishlists |
| Apple App Store | 99 美元 a year | 15% under the Small Business Program; 0% on ad revenue | Mainland China requires a game licence (版号) that individuals cannot get, so individuals must exclude mainland China |
| Poki / CrazyGames | 0 元 | Ad share 50%–60%; 100% on Poki for traffic you bring yourself | Poki over 1 亿 monthly actives; 1–5 dollars per thousand plays; strict editorial selection |

## WeChat mini games: the cheap test bed

- **Scale (May 2026 developer conference):** over 5 亿 monthly actives, about 4 亿 of them in ad-monetised games. Over 50 万 developers, more than 80% of them teams under thirty people.
- **Entry:** an individual needs no company, licence or software copyright. One ID registers five games, and the only required cost is the 30 元 verification fee.
- **The share is smaller than advertised.**
  - The widely shared 「5000 万流水不分成」 offer only covers companies with a licence launching in-app-purchase games.
  - Individuals can only monetise with ads.
  - Of the "up to 90%" ad share, only 50% is withdrawable cash. The other 40% is ad-buying credit locked inside the platform.
- **The author's 《小鸡守夜人》:**
  - Day one brought 143 players and 4 毛 8 of revenue.
  - 74% of new players came free from WeChat Search, with nothing spent on ads.
  - The weak start was the author's own mistake: no ad preloading, which shut out about 60% of players willing to watch an ad.
  - After adding preloading and moving the shop earlier, revenue per thousand impressions rose from 12.31 元 to 69.46 元 within 48 小时, and per-user daily revenue rose 24.7 倍.
- **Verdict:** a near-free place to validate a game and practise load speed, retention and the ad funnel. Getting rich from organic traffic alone is very unlikely.

## Steam: the highest ceiling, but most games lose money

- **Outliers exist.** A Korean solo developer's AI-made pixel game 《Slotbound》 sold 5 万份 in 48 小时 for 35.6 万美元.
- **The market is crowded** (Gamalytic, VG Insights and GamesIndustry data):
  - about 20,558 games released in 2025, and over 1.2 万 in the first half of 2026;
  - 47% 到 50% of games sell under 100 copies in their lifetime;
  - about 66% gross under 1,000 美元, so they never earn back the 100 美元 fee;
  - the median lifetime gross for paid indie games with real reviews is 1,100 到 3,500 美元.
- **Tax for Chinese developers:**
  - US-region income is treated as royalties, so 30% is withheld unless you file W-8BEN.
  - With the China–US treaty form, withholding drops to 10%.
  - After refunds and currency losses, about 55 到 62 of every 100 sold reaches the developer.
- **Steam has almost no free cold-start traffic.** It rewards games that hook people in short social clips and build wishlists with a free demo in Next Fest.

## Apple App Store: the lowest cut, but individuals must go overseas

- **Cost and cut:**
  - the fee is 99 美元 (about 710 元) a year;
  - under 100 万美元 of yearly net revenue, the Small Business Program cuts the commission to 15%;
  - Apple takes 0% of third-party ad revenue.
- **The blocker:** monetised games in mainland China need a 国家新闻出版署 licence, which individuals cannot apply for. So individuals exclude mainland China and publish to Europe, the US, Japan, Korea, Hong Kong, Macau and Taiwan.
- **What survives:** Apple search is fiercely competitive. Paid one-off and utility-style casual games fare better there than ad-only casual games.

## Poki and CrazyGames: the underrated web route

- **Scale:** Poki has over 1 亿 monthly players, and CrazyGames reached 3.2 亿 plays in its peak month.
- **Money:**
  - no entry fee, licence or annual fee;
  - ad revenue is shared 50% 到 60%, and Poki pays 100% on traffic you bring yourself;
  - high ad prices in Western markets give 1 到 5 美元 net per thousand plays.
- **The catch is quality.** Games pass human editorial review plus sandbox data tests on first-screen load speed, session length and retention. Rough prototypes are rejected.
- **Fit:** suits Three.js or Cocos games, and web exports from Godot or Unity.

## Which route to pick

1. **First AI-made game, least money:** WeChat mini games. Use free search traffic to learn load speed, retention and the ad funnel.
2. **Deep strategy or roguelike that holds players 30+ minutes:** Steam.
   - Put a demo out two months early and build wishlists on 小红书 and B站.
   - File W-8BEN first to avoid the extra 20% withholding.
3. **Light web game, avoiding domestic filing and licences:** polish the first screen and submit to Poki or CrazyGames, or publish to overseas App Store regions at the 15% cut.

## See Also

- [Viral AI-made web games of 2026](../ai-game-creation/viral-ai-made-web-games-2026.md)
- [tibo.dog and pstack](../ai-game-creation/tibo-dog-pstack.md), a web game distributed inside X posts
- [Retention design for AI-made casual games](retention-design-for-ai-made-games.md)
- [Century Games (点点互动): mass-testing casual games](century-games-casual-horse-racing.md), the hit-rate view from a large studio
- [Dirt Town (Skyturns)](dirt-town.md) and [Defilade (RBGames)](defilade.md), solo Steam successes
- [OpenGame](../ai-game-creation/opengame.md), which can publish to WeChat Mini Games and CrazyGames
- [Web game monetization platforms (11 routes)](web-game-monetization-platforms.md): CrazyGames Basic Launch, Poki Playtesting, Coolmath licensing, distribution networks and Arkadium
- [The first AI app casualties](../ai-industry/first-ai-app-casualties.md): 14 AI products that shut down, pivoted or were absorbed
- [The other half of an AI-game jackpot](ai-game-survivorship-and-distribution.md): survivorship, ad-driven distribution, and what made the Korean student's hit work
- [Taking a Chinese game overseas: six decision checklists](game-overseas-publishing-checklists.md): partners, channel models, markets, compliance (IARC, GRAC, Vietnam licence, Saudi data), payment
- [2026's indie hits and the funnel behind them](indie-hits-2026-funnel.md): four indies in the top ten of 2026 sales estimates, against 30244 new Steam games
- [26 genres for solo AI game devs](ai-game-genre-matrix.md): genre chart plus a sales-data reality check (Slotbound, 1,000-review rates by genre)
- [Five free tools that save video-model credits](../ai-video-creation/five-free-tools-without-video-models.md): claymation (clay stop-motion in code), china (open viral-film workflow), EasyGame (18-platform mini-game publishing), cpp-motion-guide, LocAvatar
