# Kitewake GP: Iron Skies: a 68 KB single-file 3D comic-style combat racer for the browser

> Sources: 海拥 (WeChat), "仅 68KB 的 3D 美漫空战网页游戏！开源可直玩（附源码）", 2026-12-26
> Raw: [2026-12-26-kitewake-gp-iron-skies-68kb](../../raw/game-design-cases/2026-12-26-kitewake-gp-iron-skies-68kb.md)
> Updated: 2026-12-27

## Overview

**Kitewake GP: Iron Skies** (急速苍穹) is an anti-gravity racer with guns: 6 armed hover craft, a 5.4 km spiral track, fire-jet traps and shield knockouts. Races are 3 laps against 5 rivals, under 3 minutes each. It runs in desktop and phone browsers.

The headline: **the whole game page is 67.8 KB**, with **no external models, textures or audio files**. The source is one `index.html` in the MIT-licensed haiyong-dev/moyu collection (`featured/sky-rush/`). The article doesn't say whether AI helped make it.

## Game feel

- **Auto throttle.** You don't hold forward, so attention goes to racing lines, heat, shooting and traps.
- **Heat-limited boost.** Boost reaches 540–590+ KM/H, but a 16-segment **HEAT** bar forces an overheat slowdown if you push too long. Boost pads help you stay just under the limit.
- **Interactive traps.** Shoot a fire jet's red core to shut it, with a comic **KRAK!** pop-up. A 7-round magazine reloads automatically, and emptying a rival's shield bubble knocks them out.
- **Airbrakes.** Q / E airbrakes let you carve the corkscrew sections. The results screen tracks best lap, hits and KOs.

## Four techniques worth copying for small web games

1. **Two canvases at different resolutions.**
   - **3D layer:** the Three.js scene renders at about 0.56× (716×448 in a 1280×800 window), which keeps it smooth on integrated GPUs and phones and adds an arcade grain.
   - **Overlay:** a full 2× HiDPI transparent canvas on top carries the speed lines, HUD, minimap and comic text, so they stay crisp.
2. **Procedural geometry with toon shading.**
   - **Models from code:** craft and airships are assembled from basic shapes.
   - **Track:** extruded along a closed 3D spline, with banking from curvature and corkscrew twist.
   - **Look:** cel shading and black outlines replace PBR textures.
3. **Synthesised sound.** Every sound is generated live with the Web Audio API from oscillators, noise and filter envelopes. Engine pitch follows speed.
4. **Inlined font.** The Russo One font (SIL licence) is Base64-inlined, so the first frame shows the full UI with no CDN.

These suit AI-built browser games. One self-contained file is easy for an agent to write, review and ship, and a stylised look hides the lack of art assets. Compare the community list of model-built [browser games](../ai-game-creation/awesome-gpt-6.3-astra-games.md).

## See Also

- [Community list of model-built browser games](../ai-game-creation/awesome-gpt-6.3-astra-games.md)
- [Grinmoon](grinmoon.md)
- [GPT-Ada game-dev lessons](../ai-game-creation/gpt-ada-game-dev-lessons.md)
- [20-minute prototype vs five-year game](../ai-game-creation/twenty-minute-prototype-vs-five-year-game.md): the SPGP clone row; what a quick one-file prototype is and isn't
