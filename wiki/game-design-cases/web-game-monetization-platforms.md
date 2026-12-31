# Web game monetization platforms: 11 routes to a first payout

> Sources: nnyoumi (WeChat), 别死磕Steam了：11个网页小游戏变现平台，到底哪个先能打款？, 2026-12-17
> Raw: [2026-12-17-11-web-game-monetization-platforms](../../raw/game-design-cases/2026-12-17-11-web-game-monetization-platforms.md); [2026-12-18-four-platforms-solo-ai-game-money-ledger](../../raw/game-design-cases/2026-12-18-four-platforms-solo-ai-game-money-ledger.md) (for the comparison)
> Updated: 2026-12-31

## Overview

A WeChat article sorts 11 platforms where a small web game can earn money. It ranks them on three questions: can you join now, how are you paid, and how hard is the first payout?

The premise is that Steam's pricing, review and wishlist work can take longer than making a small game. A web game is a single link that plays on phone and PC, and it has to hold a player in the first ten seconds.

The article groups the platforms into three routes: portals, distribution networks, and licensing or social platforms. The same game needs different builds and clears different bars on each route.

## The platforms

| Route | Platform | How it pays / what it asks | Notes |
|---|---|---|---|
| Portal | **CrazyGames** | Ads and revenue share start only at Full Launch | Basic Launch first: 7到21天 to a small share of players, no ads or IAP. You need 7 days live *and* 500 plays before full SDK integration |
| Portal | **Poki** | Ad revenue share | 1亿 monthly players, 10亿次 plays a month, 500多个 developers (its own page). Free Playtesting of prototypes. Leans to web exclusivity |
| Portal | **Coolmath Games** | Licensing | Curated puzzle and logic site, not only maths. Requires a build with no in-game ads or external links |
| Distribution | **GameDistribution** | Ads it places across partner sites | One SDK; the game is syndicated to hundreds or thousands of sites. Terms are in the contract |
| Distribution | **GamePix**, **GameMonetize** | Ads, periodic settlement | Thresholds, shares and minimum withdrawals differ, and public docs are inconsistent |
| Distribution | **Yandex Games** | Own console and SDK | Russian-speaking and some emerging markets |
| Distribution | **JioGames** | — | India, several device types |
| Licensing | **Arkadium** | Developer keeps 75% (its page) | Casual and card games. Requires an exclusivity period |
| Social | **Meta Instant Games** | Platform rules | Built-in sharing and invites. Assets, login and sharing must be rebuilt, not copied from the web version |
| Portal | **Y8** | Ads via its SDK | Long-running portal. Takes HTML5 and Unity WebGL |

## Five questions to ask before comparing shares

1. **Which stage pays?** CrazyGames' Basic Launch earns nothing by design: it is how the platform screens games.
2. **Gross or net?** The ad network's cut sits between gross and net ad revenue, so similar-looking shares can pay quite differently.
3. **Which revenue line?** Ads, in-app purchases or subscriptions, and licensing are separate lines. Some platforms only run ads, and some only sign licences.
4. **What does exclusivity cover?** The public materials of Poki and Arkadium both suggest exclusivity. Ask about its term, regions and platform scope.
5. **When is the first payout?** The payout threshold and cycle decide when money first arrives. Budget for the wait.

## Suggested order for a first game

1. **Get real player data:** put a playable link into Poki Playtesting or CrazyGames' Basic Launch.
2. **Keep a clean build:** keep a version with no ads and no external links ready for Coolmath-style channels.
3. **Match the genre:** decide between portals and licensing based on whether the game is casual, strategy or social.
4. **One platform at a time:** finish one platform's full release before copying to a second.

The article's own conclusion: a working link and a first screen that keeps players matter more than chasing the highest revenue share.

## Caveats

- **Sources are platform-published.** Most figures come from the platforms' own developer pages: [1] docs.crazygames.com, [2] developers.poki.com, [3] developers.coolmathgames.com, [4] arkadium.com. Distribution-network terms are not public.
- **Different from the four-platform ledger.** [Where a solo AI-made game earns money](four-platforms-for-solo-ai-games.md) gives a 50%–60% ad share for Poki and CrazyGames, and 100% on Poki for traffic you bring yourself. This article gives no share figures for either.

## See Also

- [Where a solo AI-made game earns money (4 platforms)](four-platforms-for-solo-ai-games.md)
- [Viral AI-made web games of 2026](../ai-game-creation/viral-ai-made-web-games-2026.md)
- [Retention design for AI-made casual games](retention-design-for-ai-made-games.md)
- [OpenGame](../ai-game-creation/opengame.md), which can publish to CrazyGames
- [Browser games, toys and portals roundup](browser-games-and-toys-roundup.md): what players see on Y8, CrazyGames and Poki
- [Taking a Chinese game overseas: six decision checklists](game-overseas-publishing-checklists.md): partners, channel models, markets, compliance (IARC, GRAC, Vietnam licence, Saudi data), payment
- [Releasing on Steam: the Steam Direct gates](steam-direct-release-gates.md): identity check now via Sumsub, $100 fee, 21-day wait, two-week Coming Soon page, manual review
- [Five free tools that save video-model credits](../ai-video-creation/five-free-tools-without-video-models.md): claymation (clay stop-motion in code), china (open viral-film workflow), EasyGame (18-platform mini-game publishing), cpp-motion-guide, LocAvatar
- [The 2027 game glut](ai-game-supply-glut-2027.md): Next Fest entrants doubled to 7240 in eight months; judgement, game feel and distribution matter more than building
