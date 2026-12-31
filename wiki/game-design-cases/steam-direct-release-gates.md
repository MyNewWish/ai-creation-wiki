# Releasing on Steam: the Steam Direct gates and timeline (identity check now via Sumsub)

> Sources: Steam蒸汽极客 (WeChat), "Steam重大变化利好开发者！不用再等数月 5分钟就审核完毕！", 2026-12-27 (news item citing a Steamworks notice and developer posts)
> Raw: [2026-12-27-steamworks-sumsub-identity-verification](../../raw/game-design-cases/2026-12-27-steamworks-sumsub-identity-verification.md)
> Updated: 2026-12-31

## Overview

At the end of 2026 Steamworks moved **developer identity verification to the third-party provider Sumsub**. You follow a link, upload ID, answer some questions and sometimes do a live webcam check. Developers who had been stuck in the old queue were approved within minutes: one after waiting more than 45 days, another after 3 months. This comes from one news item and developer posts; check the current flow in Steamworks itself.

**Identity is only the first gate.** Fast verification doesn't mean you can sell tomorrow.

## The gates, in order

| Gate | What it involves | Time |
|---|---|---|
| Identity verification | Sumsub: ID upload, questions, sometimes a webcam check | reportedly about 5 minutes now |
| App fee | 100 dollars per game (Steam Direct) | — |
| Tax verification | tax forms in Steamworks | — |
| Wait after paying | can't release until a full 21 days after paying | 21 days minimum |
| Coming Soon page | the store page must be public for at least two weeks before launch | 2 weeks minimum |
| Store page and build review | manual review by Valve, often more than once | normally 3–5 working days; 12–14+ during the November backlog |

## Planning implications

- **Start the paperwork early.** Pay and verify about a month before your target date, so the 21-day wait and the two-week Coming Soon page overlap with development.
- **Leave slack for review.** In November Valve admitted that build reviews had stretched from 3–5 working days to 12–14 or more. That broke release dates and Next Fest plans for small teams. The community blamed a flood of low-quality AI games; Valve cited only more submissions and a high re-review rate.
- **For AI-made games,** expect scrutiny of low-effort reskins. Show a distinct game on the store page. The demo-first, wishlist-first funnel in [Why some AI-made Steam games sell](ai-made-steam-games-that-sell.md) still applies.
- **Faster alternative:** if Steam's process is longer than the game itself, [web-game platforms](web-game-monetization-platforms.md) take a single link.

## See Also

- [Why some AI-made Steam games sell](ai-made-steam-games-that-sell.md)
- [AI-made games: survivorship and distribution](ai-game-survivorship-and-distribution.md)
- [Web-game monetization platforms](web-game-monetization-platforms.md)
- [Taking a Chinese game overseas: six decision checklists](game-overseas-publishing-checklists.md)
- [Five free tools that save video-model credits](../ai-video-creation/five-free-tools-without-video-models.md): claymation (clay stop-motion in code), china (open viral-film workflow), EasyGame (18-platform mini-game publishing), cpp-motion-guide, LocAvatar
- [The 2027 game glut](ai-game-supply-glut-2027.md): Next Fest entrants doubled to 7240 in eight months; judgement, game feel and distribution matter more than building
