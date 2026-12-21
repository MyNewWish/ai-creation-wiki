# Starglade: a full 5v5 MOBA in the browser

> Sources: kevintngo/starglade-astra README and server guide, collected 2026-12-21; 闲月 (WeChat), 开源项目推荐：一个复刻的 AI MOBA 对战游戏，即开即玩（附网址）, 2026-12-15
> Raw: [starglade-readme](../../raw/game-design-cases/starglade-readme.md); [2026-12-15-starglade-browser-moba](../../raw/game-design-cases/2026-12-15-starglade-browser-moba.md)
> Updated: 2026-12-21

## Overview

Starglade is a three-lane 5v5 MOBA that runs in the browser with Three.js and WebGL 2. It needs no client and no account. You pick a Pilot, push the lanes, destroy the Pylons (towers) and break the enemy Orrery (base). In solo play the whole match runs on your device, with four allied bots and five opposing bots. You can play it at kevintngo.github.io/starglade-astra.

The WeChat article calls it a remake with the feel of 王者荣耀. It argues that AI now makes copying a game easy. That is the writer's opinion: neither the article nor the repo says AI was used to make it. The Pilots, arenas and names are its own.

**Licence: the source is public, but there is no licence file.** The repo lists only bundled dependencies (three 0.187.0 and fflate, both MIT). Without a licence, the code and art can't legally be reused. You can only study it.

## Scope grew in a week

| | Article (at publication) | README (current) |
|---|---|---|
| Pilots | 20 | 200, 40 per position |
| Arenas | Aster Reach, Hotel Palma | adds Jackpot City |
| Multiplayer | none; bots only | optional online play: public queue by arena, private rooms with a nine-character invite code, 1–10 humans with bots filling the rest |

Changing the arena changes the scenery and every Pilot's outfit, but keeps routes, rules and stats. That makes a theme a cheap reskin rather than new content. In Hotel Palma the river becomes a swimming pool.

## Design and tech worth copying

- **One codebase for desktop and touch.**
  - Desktop: right-click to move and attack, hold Q/W/E/R to aim and release to cast, P opens the shop.
  - Touch: a left stick, drag a skill to aim it, tap your gold to open the shop.
  - Desktop, portrait and landscape layouts are all supported.
- **Pilot browser.** You can search 200 Pilots by name or outfit and filter by position. Selecting an ability plays its animation before you pick.
  - Example: Sola, the "Dawn lancer", can glide over low walls and store sunlight for her next attack.
- **Local bot AI** runs all nine other players with no backend, so a match starts instantly.
- **Packed assets.** Maps, characters and skills ship as `.gz/.arc/.lgr/.wld` packs, unpacked in the browser with fflate.
- **Layered music.** Four moods (garden, siege, skirmish and travel) each have 24 segments and switch with the state of the match. There are also voice lines. Sound starts only after the player's first interaction.
- **Offline play.** **Save** in settings downloads all Pilots, music and voices, and a PWA manifest lets you install the game.
- **A full settings menu:** dynamic resolution, frame cap, shadows, bloom, camera shake, reduced motion, data saver and aim assist.
- **Multiplayer that survives drops.**
  - One Node process handles matchmaking and every live room. The host runs on Docker Compose with Caddy providing HTTPS and WebSockets.
  - Public queues start after 20 seconds, sooner if all ten seats fill.
  - If a player disconnects, a bot takes their seat within seconds. Reconnecting in the same tab within 90 seconds gives the seat back.
  - The GitHub Pages build stays solo-only until you point it at a match server.

## Why it matters here

A full MOBA once took a studio. This is a one-repo browser game with 200 characters, bots and online play. Like [Defilade](defilade.md), it shows small teams now taking on genres thought too heavy for them. It is also a high reference point for [AI-made web games](../ai-game-creation/viral-ai-made-web-games-2026.md), whose scope usually stops at casual games.

## See Also

- [Defilade](defilade.md)
- [Viral AI-made web games](../ai-game-creation/viral-ai-made-web-games-2026.md)
- [Three.js skill VFX in xianmen](../game-engines/threejs-skill-vfx-xianmen.md)
- [mini-browser-games](../ai-game-creation/mini-browser-games.md): 106 single-file web games, at the other end of the scale
