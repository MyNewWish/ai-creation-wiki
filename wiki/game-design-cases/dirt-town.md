# Dirt Town (Skyturns): a solo-developed earthmoving hit on Steam

> Sources: 罗斯基 (WeChat), "单人开发，十天2400万流水，Steam玩家花钱给自己找了个工地上班", 2026-12-16
> Raw: [2026-12-16-dirt-town-solo-dev-24m-in-ten-days](../../raw/game-design-cases/2026-12-16-dirt-town-solo-dev-24m-in-ten-days.md)
> Updated: 2026-12-17

## Overview

*Dirt Town* is an open-pit mining and earthmoving sandbox by the Swedish solo developer Joakim Tall (studio Skyturns). It launched in Steam early access on December 4. It has low-poly art, two launch maps and a thin economy, yet it reached the Steam global top-sellers chart. The article credits one obsession: **getting dirt right**. No AI tooling is involved; it is here as a reference case for what a single developer's game can achieve and why.

## Results (estimates)

- **Sales:** Video Game Insights (VGI) estimates 22.3万份 (about 223 thousand copies) and about 360万美元 (约合人民币2414万元) in gross revenue within about ten days. Average playtime was 12.5 hours. The China launch price was 69.6元.
- **Concurrent players:** the free demo opened on November 13 and peaked at 4635 two days later (SteamDB). The paid launch followed three weeks later. By the second weekend after launch the peak was 27079, nearly 6 times the demo's.
- **Reviews:** Overwhelmingly Positive on Steam. Professionals joined in: an Australian with 15 years in open-pit mining and earthworks praised the dozer auto-levelling.

## Why it works

- **Soil simulation as the core.** Soil piles up in front of the dozer blade and spills over its sides. Leftovers cling in an excavator bucket until you shake them out. Underground layers of sand and clay behave differently, and moisture changes how soil moves. Rocks, trees and vehicles take part in the simulation, and every terrain change is saved.
- **Water raises the difficulty.** The Australian reviewer spent hours trying to dam a river for a causeway while the water kept finding new paths. A December 10 update added culverts.
- **Roads are felt, not just counted.** Trucks rut soft ground, rain pools in low spots, and a loaded truck needs a better road than an empty one. Players crush mined rock into gravel, then spread, level and roll it, with survey stakes for grade and curves. The article's point: in most management games a road is an efficiency percentage, but here the bend that nearly rolled your truck yesterday is safe today.
- **Self-generating work.** Mining needs roads, roads need gravel, gravel haulage shapes the mine layout, and digging deeper forces road rework. That loop is why two maps sustain double-digit hours.
- **Hands-on co-op.** Up to four players can each take a machine, such as excavator, loader or dump truck, and leave the cab anytime to jump into another.

It competes with bigger studios: weltenbauer.'s Construction Simulator series, with its licensed real machines, and Saber Interactive's RoadCraft. Dirt Town can't match their machine range or mission variety. It wins on the depth of its simulation.

## The developer's path

Joakim Tall started *Skyturns*, a physics-driven stickman runner for mobile, in 2012 and released 1.0 two years later with 50 levels. He kept the core feel unchanged for years. In 2022, after passing 1 million downloads, he declared it finished. The last piece was user-generated content:
- a level editor shipped in 2020;
- two years later, players could publish their own tracks and race each other live.

With Dirt Town, user creation arrived at launch rather than a decade later.

## Retention risk and response

A Steam reviewer with nearly 47 hours said motivation faded once the equipment goals were met, after selling a quartz pillar and buying a roller. Skyturns' answers so far:
- **Site editor at launch.** Players set geological layers, material density, soil moisture and even the dip angle of the ore layers. A tilted ore body changes where to dig, how long the haul ramps must be and where the crushers go. The article argues a new site like this is worth more to a small team than extra vehicles.
- **Steam Workshop (December 14)** with vehicle mods. Friends who join a co-op session download the host's mods automatically.
- **Roadmap:** a large snow update, with forestry, mining, road building, off-road and racing as directions.

## Takeaways for small (and AI-assisted) teams

- Depth in one simulated material can beat breadth of content.
- Ship a demo first, then sell. A creator toolset (editor, mods) extends the life of a thin launch.
- Content volume is cheap to generate with AI. The scarce part this case shows is the feel of the core system and how long it holds players.

## See Also

- [Viral AI-made web games](../ai-game-creation/viral-ai-made-web-games-2026.md), which ends on a hand-made hit as well
- [AI game creation tools compared](../ai-game-creation/ai-game-creation-tools-compared.md)
- [Retention design for AI-made casual games](retention-design-for-ai-made-games.md)
- [Defilade](defilade.md), another solo Steam hit from the same week
- [《卷尺人》 Tape Man](tape-man.md): jam prototype to Steam puzzle game
