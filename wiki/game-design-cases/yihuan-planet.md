# 《异环星球》: factory + bug-defence mini-program game, devlog of the Fortress Turtle update (0.80.664)

> Sources: 硅基高级生物 (WeChat), "异环星球新兵种：能架炮360度轰虫的重甲龟", 2026-12-24 (four update cards)
> Raw: [2026-12-24-yihuan-planet-fortress-turtle-update](../../raw/game-design-cases/2026-12-24-yihuan-planet-fortress-turtle-update.md)
> Updated: 2026-12-24

## Overview

《异环星球》 is a WeChat mini-program game, playable through the mini program 「工厂大玩家」. From the cards it combines a **factory production line** with **defending a base against bug swarms**, and units deploy from cards in tiers T1–T3. The post is a short **update announcement** for version 0.80.664: four cards plus a caption, in the style small studios use to keep players engaged between patches.

The post doesn't say how the game or its art was made. It is filed here as a case study of **how a small game presents an update**, and of a few readable unit-design choices.

## What the update adds

- **A new unit, the 堡垒重甲龟 (Fortress Heavy-Armour Turtle), TOR-001.** It is air-dropped in and has two modes:
  - **Moving:** it walks on four legs and follows your defence line.
  - **Deployed:** it locks its legs and fires its cannon **360°** at bugs.

  It also carries an ammo supply on its back. The card shows a **turnaround sheet** of both forms beside the in-game 3D view.
- **The three-parachute emergency ammo drop**, a new T1 card:
  - drops 72 rounds;
  - uses **zero power** and takes **no grid slot**, so it can be used at once;
  - the post frames it as rescue when ammo runs out.
- **Codex preview:** T2/T3 cards can be viewed any time without unlocking them.
- **A full toy-style UI:** a toy-building-block look with a rounded, thick-outline HUD, so the production line and the battlefield read at a glance.
- **Base destruction:** when the base falls, it breaks into **14 pieces** that roll and shatter in stages, with three stages of fire and smoke.

## Design notes worth borrowing

These are the wiki's notes, not the author's:
- **Two modes in one unit.** A unit that walks to keep up and then plants itself to fire 360° gives a choice between mobility and coverage. The turnaround sheet doubles as the spec an artist or an AI image model needs to keep both forms consistent.
- **A pressure-release valve.** A zero-cost, slot-free emergency resupply forgives a resource mistake without removing the resource system. It is the same idea as the comeback mechanics in [Retention design for AI-made casual games](retention-design-for-ai-made-games.md).
- **A spectacle on loss.** A staged 14-piece collapse turns the fail screen into a reward to watch, a cheap way to soften losing.
- **Update posts as retention.** One unit, one quality-of-life fix, one UI pass and one spectacle per post, ending by asking players which new feature they want to try first A steady stream of small, visual updates is how solo and small teams keep a mini-program audience; see [Where a solo AI-made game earns money](four-platforms-for-solo-ai-games.md).

## See Also

- [Retention design for AI-made casual games](retention-design-for-ai-made-games.md)
- [Where a solo AI-made game earns money (4 platforms)](four-platforms-for-solo-ai-games.md)
- [Casual-game mechanic mashups (一周游语 Vol.168)](casual-mechanic-mashups-late-2026.md)
- [Overseas new mobile games to watch, No.4](overseas-new-mobile-games-no4.md)
