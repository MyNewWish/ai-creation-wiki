# 《卷尺人》 Tape Man: from a two-day jam prototype to Steam

> Sources: indienova (WeChat, user-submitted dev diary), 从Game Jam到Steam发售，《卷尺人》的迭代历程, 2026-11-29
> Raw: [2026-11-29-tape-man-from-game-jam-to-steam](../../raw/game-design-cases/2026-11-29-tape-man-from-game-jam-to-steam.md)
> Updated: 2026-12-19

## Overview

《卷尺人》 (Tape Man) is a puzzle game about throwing tape measures. RoyRosta handled development and Lilin the art. It shipped on Steam after 一年半 (a year and a half) of development, as a game of about 4 小时.

It began as a two-day prototype for the GMTK 2024 Game Jam. The theme was Build to Scale, which led from size to a tape measure to measuring. The jam version is still playable at royrosta.itch.io/tapeman.

This is a non-AI dev diary. It is here because it shows clearly how a jam mechanic grows into a full game.

## Core mechanic

You throw tape measures to measure every edge of a room. An extended tape becomes a platform to stand on and also an obstacle in your way, so the puzzles come from the order and position of your throws.

## How it grew

| Step | Change | Source of the idea |
|---|---|---|
| After the jam | Hidden mechanics revealed by level structure, on a connected map. Early idea: tapes gain properties (attachable, bouncy, one-way) at certain lengths | 《闰跃之年 Leap Year》 |
| Cut | Deadly bouncing balls you fence in with tapes. Dropped to focus on puzzles over platforming; the idea of separating things lives on in yellow paper-strip obstacles | own prototype |
| 2025 年 8 月 | From unlimited tapes to tapes you collect, which raise your cap (an ability lock, metroidvania style) | 《Öoo》 |
| Obstacles | Measured obstacles vanish only while the tape stays on them, and gain solid thickness | 《Elechead》's powered obstacles |
| 2026 年 1 月 | A level editor for fast iteration | — |
| Tape vs. player | Dodge tapes → tapes overlap the player (kept for blue blocks) → the player's body blocks a tape | iteration |
| Recall rule | Tapes return when you touch a save point, not when you change rooms. This enables cross-screen puzzles, makes skipping a save point part of a solution, and lets some objects act differently on- and off-screen | 《Öoo》's save points |

## Design lessons

- **Teach through levels first, then add diagrams where that fails.** Some mechanics were triggered in tutorials but not understood, because they were unintuitive and happened too fast. Illustrations went mostly into the level *after* the tutorial.
- **Make each mechanic explain itself.** One-way walls changed from slash marks on the passable side to an arrow pointing one way.
- **Promote better unintended solutions.** Playtesting mainly hunted unintended solutions. Where a player's solution was more fun and reasonable than the designed one, the level was adjusted to make it the intended answer.
- **Pick a style that fits the mechanic.** After two rejected art drafts, everything happens on paper, with scene elements drawn as doodles or coloured paper scraps.
- **Name your inputs.** The dev credits three drivers: the jam theme, ideas taken from great games, and playtest feedback.

## See Also

- [Retention design for AI-made casual games](retention-design-for-ai-made-games.md)
- [Dirt Town (Skyturns)](dirt-town.md): another small-team Steam case
- [Defilade (RBGames)](defilade.md)
