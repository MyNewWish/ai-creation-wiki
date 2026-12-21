# mini-browser-games: 106 vibe-coded single-file web games and how they are audited

> Sources: wangzifan396-wzf/mini-browser-games README, rating standard, tier list and quality-audit write-up, collected 2026-12-21; 码农学AI (WeChat picture post), 106 款网页小游戏：打开就能玩, 2026-12-19
> Raw: [mini-browser-games-readme](../../raw/ai-game-creation/mini-browser-games-readme.md); [2026-12-19-mini-browser-games-106-web-games](../../raw/ai-game-creation/2026-12-19-mini-browser-games-106-web-games.md)
> Updated: 2026-12-21

## Overview

mini-browser-games is an MIT repo of **106 active games, each a single self-contained HTML file**. You play them online on GitHub Pages, or download and double-click them to play offline, with no build, backend or external assets. Most games have save codes for moving progress between devices. 18 more games are kept as an archive but are no longer maintained.

The README itself doesn't say how the games were made. The author's own write-up in `docs/` says they were made with **Vibe Coding**. Its main lesson is the part worth reading: once AI can write a game that runs, the hard problem becomes proving that it actually works and is worth playing.

## What's in it

- **Genres:** card roguelike, tower defence, auto chess, idle production chains, MOBA, tactics, farming, chess and many puzzles.
- **Flagships:**
  - 星团大作战: an eating-arena game with ten modes, also shipped as a Windows 1.0.0 build with LAN rooms and self-hosted HTTPS/WSS rooms;
  - 星炉工坊: idle production chains;
  - 山海伏魔录: a card roguelike.
- **Mobile support** varies by game.
- **Online multiplayer** needs your own server. No public server is provided.
- **Tier counts** (GAME_TIERS.json): SSS 3, SS 6, S 18, A 78, C 1, E 18 (archived).

## Quality control for vibe-coded games

**A rating standard with hard gates.** Games are scored on six weighted dimensions:

| Dimension | Weight |
|---|---|
| Core fun and decision density | 30 |
| Content volume and variation | 25 |
| Replay and long-term structure | 15 |
| Input feedback and presentation | 15 |
| Desktop/touch experience and stability | 10 |
| Originality | 5 |

Automated results can prove content, rules, compatibility and stability, but they can never on their own award S, SS or SSS. SSS needs at least two complete manual long playthroughs.

**Demote samey games.** The check compares what the player actually does, not the theme. A set of levels where one layout or answer wins everywhere, or where levels only rename the same rules, is demoted to E and archived. The README records the reasons. One is 「12 关只有 3 套规则，每组四关仅更名」 (12 levels, only 3 rule sets, each set of four just renamed). Another is 「同一布局覆盖 12 城，第一年全部三星」 (one layout covers all 12 cities, three stars in year one). This is a useful defence against the AI habit of padding content.

**Two layers of automated audit**, run with Playwright:

1. **A smoke test of the whole repo.** Every page is opened at desktop 1440×900 and mobile 390×844. The test checks HTTP status, JS errors, console errors, the viewport meta tag, horizontal overflow, whether the canvas and controls are visible, and whether a start button can be found. The run of 2026-07-18 covered 200 pages with zero failures. It also flagged 17 "weak pages", a heuristic list for a human to check.
2. **A deep regression for each game when it is promoted to S.** It uses real drags, swipes and keys, and covers win, lose and retry, stars and progression, old-save migration, clamping of out-of-range fields, cross-device save codes, and mobile dialogs.

**Lessons from the write-up:**

- **Drive real input, not internal functions.** A test that calls `launchProjectile()` proves nothing about the mouse. One physics game created its projectile as static, so the projectile never left, even though the page and buttons looked fine. Only a scripted mouse drag caught it.
- **Saves are part of gameplay.** Test that:
  - old data still loads;
  - an export/import round trip keeps the key fields;
  - out-of-range fields are clamped;
  - the game resumes at the last safe checkpoint.
- **After the AI implements, switch it to a reviewer role** with fresh questions:
  - What happens on first entry, or on a refresh mid-run?
  - Does the last level settle through the same path as the others?
  - What happens when an old save lacks a new field?
  - Can buttons still be reached when a mobile dialog is taller than the screen?

  The AI tends to assume its own structure is right.
- **Automation is the floor, not the ceiling.** It can't tell you whether a game is fun. Treat AI output as a candidate implementation to test, not as done.

**Starter kit for your own vibe-coded project:**

1. Fix one desktop viewport and one mobile viewport.
2. Log page errors and console errors.
3. Perform one real core action.
4. Save a desktop screenshot and a mobile screenshot.
5. Run an export/clear/import save regression.
6. Turn every real bug into a permanent test.

## See Also

- [Viral AI-made web games](viral-ai-made-web-games-2026.md)
- [Retention design for AI-made casual games](../game-design-cases/retention-design-for-ai-made-games.md)
- [Open-source games list](../open-source-games/open-source-games-list.md)
- [TJ Codely in Unity: 《豆豆 Dusty》](tj-codely-dusty-unity.md): another case where passing automated checks was not the same as playing well
- [Browser games and creative toys roundup](../game-design-cases/browser-games-and-toys-roundup.md)
