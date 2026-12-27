# PaperRoute: a Paperboy-inspired 3D browser game built with GPT Astra and Blender, with a fully tracked devlog

> Sources: PaperRoute landing page, devlog and play page (paperroute.lol), collected 2026-12-27 (shared by the wiki owner as a high-quality AI-made game)
> Raw: [2026-12-27-paperroute-site-and-devlog](../../raw/game-design-cases/2026-12-27-paperroute-site-and-devlog.md)
> Updated: 2026-12-27

## Overview

**PaperRoute** is a free browser game (WebGL 2) about a morning paper round in the fictional town of Cedar Hollow, USA. The developer, BuiltBySketch, made it with **GPT Astra and Blender**, through a tool called Graft. The devlog publishes every checkpoint, plus the hours and tokens behind the whole build.

- **The week.** There are seven mornings, Monday to Sunday, and each is busier than the last. The first is a quiet street with 40 houses, 10 subscribers and 3 lives. Each morning is graded S, A, B or C.
- **The loop.**
  - Raised mailbox flags mark subscribers. The bike pedals itself, and you steer, speed up or brake.
  - Throw while the delivery window is open. Clean deliveries build a streak, up to ×5.
  - A perfect morning pays 2,500 points and **adds a subscriber**. A missed one cancels.
  - **Subscribers are your health bar for the week**, so a messy day makes tomorrow harder.
- **Hazards.** A dog that spots you at thirty metres (throw him a paper or out-pedal him), children, potholes and cars. A radar shows the houses ahead. X smashes windows for points.
- **Platforms.** It plays on desktop (arrows, Space, mouse aim) and on phones (drag and tap). The leaderboard takes an optional X handle and no email. It's seeded with synthetic launch scores.

## How it was made (devlog)

**The idea.** The author loved Paperboy on the Game Boy and once did a paper round. They call the game "completely inspired by it, but it isn't a copy", with its own art direction.
- **First attempt.** One with Fable in July went nowhere.
- **Astra.** Given the original game as a reference, Astra "almost one-shotted it in its own art style". The author wanted something more 3D and immersive, so they changed the camera angle and made it dynamic.
- **The goal.** A game playable end to end, not another demo prototype.

| Devlog totals (1 July – 12 September 2026) | |
|---|---|
| Tracked time | 39h: 25.2h human + 13.8h agent-only |
| Agent runtime | 30h 15m (summed across parallel agents) |
| Tokens | 1.56B (26.2M input, 6.0M output, 1.53B cached) |
| API value | $2,175.36 (repriced usage, not extra spend) |
| Commits / checkpoints | 90 commits; 69 archived checkpoints |
| Active days | 11 |
| Net code change | 769,390 lines across 4,458 files |

The landing page rounds these to 35h, 1.51B tokens and 69 checkpoints.

**The human share is falling.** Presence tracking began on 6 September. In the measured window, human time was 5.1 hours against 10.4 hours agent-only. The 20 to 30 minutes spent writing the original brief weren't tracked.

The build went through these stages:
1. **Plan.** The first commit holds only a PRD, engineering standards and an architecture contract. There's no runnable app.
2. **Grey-box feel prototype:** ride, throw, the dog and the signature camera.
3. **P1 vertical slice:** one day's flow with obstacles and a newspaper results screen.
4. **Art direction.** A study of Abeto's Messenger led to a cel look and an authored 3D rider.
5. **Playtest fixes** to steering feel and throw arcs.
6. **Browser build** with aimed ballistic throws, a curved neighbourhood, pencil contours and mobile multitouch.
7. **Art studies** of riders, houses, trees and props.

## Lessons

- **Same shape as other careful builds.** Docs and contracts come first, then a grey box for feel, a vertical slice, an art pass, and playtest fixes. That's the order in [Mercy Creek](../ai-game-creation/mercy-creek.md), [Sac's Little Prince](../ai-game-creation/sac-little-prince-ai-3d-game-workflow.md) and the [grey-boxes-first advice](../ai-game-creation/solo-game-dev-15-open-source-projects.md).
- **Inspired-by, not a copy.** The author kept a classic's core loop but changed the camera, art and progression (subscribers as health, weekly grades). That is the line to stay on when a model can almost clone a reference game in one shot.
- **Cost is visible.** About $2,175.36 of API value and roughly 39 tracked hours for a polished, end-to-end playable browser game. It's a useful reference point next to one-prompt games in [Viral AI-made web games](../ai-game-creation/viral-ai-made-web-games-2026.md).

## See Also

- [Viral AI-made web games (late 2026)](../ai-game-creation/viral-ai-made-web-games-2026.md)
- [Mercy Creek](../ai-game-creation/mercy-creek.md)
- [Retention design for AI-made games](retention-design-for-ai-made-games.md)
- [Web game monetization platforms](web-game-monetization-platforms.md)
