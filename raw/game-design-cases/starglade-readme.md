# Starglade README (excerpt)

> Source: https://github.com/kevintngo/starglade-astra (README.md, server/README.md, third-party.txt at commit e1ea604b9cfb2d5527c40c93f9ec77d96e8e8964, 2026-12-15)
> Collected: 2026-12-21
> Published: unknown

> **Note:** The repository has no LICENSE file (third-party.txt lists only bundled dependency licences, e.g. fflate 0.8.4 MIT and three 0.187.0 MIT), so the README is not reproduced; this is a paraphrase with names and numbers verbatim.

## Facts

- Browser game: choose one of 200 Pilots and fight across three arenas; push three lanes, take down the pylons, break the enemy orrery. Solo matches run on your device with four allied bots and five opponents.
- Play online (on a server with multiplayer enabled): generated guest names, no accounts, custom names or chat. Public match groups players by arena; queue normally starts after 20 seconds, sooner if all ten seats fill. Private room: host picks arena and bot difficulty, nine-character invite code. One to ten people; bots fill remaining seats; each Pilot once per match.
- After a network drop a bot takes over within a few seconds; reconnect in the same tab within 90 seconds to reclaim the seat.
- Local: `npm ci --ignore-scripts`, `npm start`, Node.js 22.14 or newer, http://127.0.0.1:3000/.
- Solo: 200 Pilots, 40 specialists per position; search by name or outfit, filter by position; ability previews with animation.
- Arenas: Aster Reach, Hotel Palma, Jackpot City — change scenery and every Pilot's outfit while keeping routes, rules and stats. Desktop, portrait and landscape; WebGL 2 required.
- Controls: desktop right-click to move/attack, hold Q, W, E or R to aim and release, P shop, Esc pause; touch left stick, drag a skill and release, tap gold for shop.
- Built with Three.js; music and voice play after first interaction; Save in settings for offline play.
- server/README.md: one Node process owns matchmaking and all live rooms; Docker Compose with Caddy for HTTPS and WebSocket proxying; MAX_MATCHES setting (example 2); /healthz endpoint; the GitHub Pages release stays solo until an external match server is configured (`npm run configure -- <origin>`).
