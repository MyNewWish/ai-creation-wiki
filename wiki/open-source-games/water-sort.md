# Water Sort Puzzle (Evgeny-/water-sort)

> Sources: Evgeny-, Evgeny-/water-sort README, lab README and GAME_DESIGN.md, collected 2026-12-17
> Raw: [water-sort-readme](../../raw/open-source-games/water-sort-readme.md)
> Updated: 2026-12-17

## Overview

Water Sort Puzzle is an MIT-licensed browser version of the water-sort casual genre. It is free, has no ads, and runs on phones and desktops at evgeny.io/games/water-sort. The deployed game lives in `lab/`: TypeScript, Three.js and Vite, with the rules engine, solver and level builders. An earlier React 19 + Framer Motion version in `src/` is kept for reference but no longer deployed; GAME_DESIGN.md documents that earlier version. A GitHub Actions workflow builds `lab/` and publishes it on every push to main.

It is worth studying less for the genre than for how the levels are made: every level is generated once, checked by a solver and measured for difficulty, rather than shuffled at random each time.

## How it plays

Pour colours from bottle to bottle until each holds one colour. The whole top block of one colour moves at once, as much as fits. There is no lose state; undo, restart and hints are free. Stars reward efficiency: solve at par for three stars, where par is the proven optimum wherever the solver can prove it.

The water is rendered as a real volume in the glass. A bottle tilts until the water reaches the lip, the surface stays level, and the stream, splashes, bubbles and corks are animated.

## Difficulty tracks and mechanics

- **Four tracks:** Easy, Medium, Hard and Very hard, each 25 levels with its own progress (`track0`–`track3.json`). Difficulty rises gently along a track and every 5th level is a challenge. A free mode offers any mechanic at any difficulty.
- **Six mechanics**, introduced early and combined:
  - **Jar:** holds 8 portions of its labelled colour; nothing pours out.
  - **Orders:** cups arrive one by one to be filled with their colour.
  - **Locks:** a chained bottle opens when you complete a bottle of the lock's colour.
  - **Valve:** pours its bottom layer, so it is a queue, not a stack.
  - **Mini flask:** half a spare bottle, 2 portions, that must end up empty.
  - **Hidden layers:** a "?" hides a colour until that layer reaches the top. It works as a modifier on any of the other mechanics.

## How the levels are made

- **Difficulty is planning effort.** A search tries the natural moves first and backs out of dead ends, like a player using undo. The more positions it explores per move of the solution, the harder the level: D = log2(positions explored per solution move) / 6.
- **Hard levels are built, not found.** Random layouts are almost always easy by that measure, so harder levels are hardened: portions are swapped between bottles while the level stays solvable and the effort climbs toward the target.
- **Each track follows a target curve.** Levels land on average within 2–3 points of it, and a rebuild only replaces a saved level when it lands closer to its target.
- **Tooling:** `npm run tracks` rebuilds all four tracks (slowly), `npm run free` the free-mode pool, and `npm run report` an analysis page. The lab's solver includes BFS, beam and effort searches.

The earlier React version used a simpler pipeline: a Fisher-Yates shuffle of all colour segments, then a BFS solver with canonical state hashing capped at 300,000 states. That pipeline set par from the solver and rejected levels that were unsolvable or too easy (par < 3), retrying up to 50 attempts. Its design doc notes the puzzle is NP-complete in general, and that with 1 empty tube solvability is not guaranteed.

## Design notes from the earlier version

GAME_DESIGN.md also records a scoring model:
- 100 base;
- +20 per move under par, -5 per move over;
- x1.5 with no undo, x1.2 with no restart;
- combo bonuses for back-to-back tube completions.

It also lists unbuilt plans: daily challenges, streaks and star-unlocked cosmetics. All helpers are earned in play, never bought.

## AI involvement

Neither README says AI tools built the game. The only trace is the lab's report script, whose default link points to a claude.ai artifact. Treat it as an ordinary open-source game, not an AI-made one.

## See Also

- [Century Games (点点互动): mass-testing casual games](../game-design-cases/century-games-casual-horse-racing.md), which tested 7 Sort-style games in 2026 and stopped a water sort title
- [Retention design for AI-made casual games](../game-design-cases/retention-design-for-ai-made-games.md), on the daily challenges and meta layers this game has not built yet
- [Open source games list](open-source-games-list.md)
- [Don't generate the whole game first](../ai-game-creation/eight-stage-ai-game-workflow.md), whose generator → solver → difficulty-evaluator stage this game implements
- [Casual-game mechanic mashups (一周游语 Vol.168)](../game-design-cases/casual-mechanic-mashups-late-2026.md): commercial sort/jam hybrids
