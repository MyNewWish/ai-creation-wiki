# Ten hit Chinese mini-games, broken down to their core mechanics (and why a reskin alone isn't enough)

> Sources: Mahule的宝藏 (WeChat), "10款爆款小游戏的底层机制，复刻配方全拆了", 2026-12-27
> Raw: [2026-12-27-ten-hit-mini-game-mechanics-recipes](../../raw/game-design-cases/2026-12-27-ten-hit-mini-game-mechanics-recipes.md)
> Updated: 2026-12-27

## Overview

A WeChat guide aimed at **Douyin mini-game sites** argues that you don't need a new mechanic. China's mini-game hits come down to a handful of core loops you can reskin and retune with AI. It breaks down ten games, each with a mechanic summary, a colour palette and a paste-ready Chinese prompt (the prompts and art aren't reproduced here).

**What all ten share:**
- portrait orientation;
- **single-tap controls**, playable with one tap inside a feed;
- a results screen that makes a **shareable score card**.

The low barrier to entry and the urge to share are the base everything else sits on.

## The ten mechanics

| Game | Core loop | Fixed values to keep |
|---|---|---|
| 羊了个羊 (layered match-3) | Tap uncovered tiles into a tray; three of a kind clear; a full tray loses. A 3-second tutorial level, then hidden layers for "one step short" frustration, but always solvable. Regional leaderboards drove sharing | **7-slot tray** |
| 抓大鹅 (cluttered match-3) | The same tray rule on a 3D heap of items in a wok, with a reshuffle button and a countdown; the result card shows time and province | 7-slot tray; a 15-second first level |
| 合成大西瓜 (physics merge) | Tap where to drop; identical pieces merge on contact into the next size; chain reactions | **11-level ladder**; lose after 3 s over the top line |
| 沉浸式清洁达人 (ASMR cleaning) | Scrape, foam and pressure-wash a dirt layer (a Canvas two-layer mask), with a live cleanliness % and a before/after card. No losing | Three tools; tap-burst in the feed, swipe on the detail page |
| 打螺丝 (screw puzzle) | Tap screws into same-colour 3-hole boxes, else into holding holes; unpinned boards fall | **5 holding holes**, the difficulty knob |
| 捞火锅啊 (hotpot frenzy) | Pick ingredients from a nine-cell pot to match orders before they overcook; combos and hearts | 6 ingredients; a 60-second round |
| 文字玩出花 (meme hunt) | Find 8 anachronistic objects in a retro room; players stuck on the last one ask in the comments, which is free traffic | 8 hotspots; one free hint |
| 向僵尸开炮 (roguelike defence) | An auto-firing turret; level-ups pause for a 3-choice upgrade card | Upgrade-pool depth (the most stat-heavy of the ten) |
| 咸鱼之王 (tap and loot) | Auto-attack plus tap for crits; chests per stage; three upgrade buttons | A quirky hero is the whole differentiator |
| 跳一跳 (charge and jump) | Hold to charge, squash-and-stretch with a rising tone; consecutive centre landings score 2, 4, 6 | Feel; blocks can carry brand shapes, which suits sponsored work |

## Where to start

By the guide's difficulty sorting:
- **Simplest mechanics:** merge, charge-and-jump and cleaning. Validate the feel first.
- **Level design matters:** tile-tray, wok and screw puzzles. **Don't change the fixed slot and hole counts.**
- **Growth curves matter:** roguelike defence and tap-and-loot.
- **Theme and memes matter:** hotpot and meme-hunt. Prepare the art and jokes first.

## Read it with the counter-evidence

- **Reskins drown.** The same account's sales check found 95 Flappy Bird clones in one day of new iOS games ([26 genres for solo AI game devs](ai-game-genre-matrix.md)). Use these loops to **learn feel and pacing**. Ship with a real twist (a theme, a social hook, a level idea), not just new art.
- **Clone carefully.** Copying a specific game's name, art or levels invites takedowns. The mechanics are generic; the assets aren't. The guide itself credits its materials to another creator.
- **Retention isn't automatic.** 羊了个羊's spread came from time structure and social play, not only the tray rule; see [Retention design for AI-made games](retention-design-for-ai-made-games.md).

## See Also

- [26 genres for solo AI game devs](ai-game-genre-matrix.md)
- [Retention design for AI-made games](retention-design-for-ai-made-games.md)
- [Casual-game mechanic mashups](casual-mechanic-mashups-late-2026.md)
- [Century Games (点点互动): mass-testing casual games](century-games-casual-horse-racing.md)
- [Web game monetization platforms](web-game-monetization-platforms.md)
- [20-minute prototype vs five-year game](../ai-game-creation/twenty-minute-prototype-vs-five-year-game.md): a three-prompt recipe to prototype your own loop, and why not to clone
