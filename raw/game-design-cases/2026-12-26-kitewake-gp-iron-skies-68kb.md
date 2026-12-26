# 仅 68KB 的 3D 美漫空战网页游戏！开源可直玩 (A 68KB 3D comic-style air-combat web game, open source)

> Source: https://mp.weixin.qq.com/s/9CvKpZFIX_1NVdrSEtmPWQ
> Collected: 2026-12-26
> Published: 2026-12-26 (WeChat account 海拥)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. Source repository haiyong-dev/moyu (directory featured/sky-rush/): MIT, 1228 stars at collection. The article doesn't say how the game was made.

## Facts the wiki cites

- Kitewake GP: Iron Skies (急速苍穹): 6 armed hover craft, a 5.4 km high-altitude spiral track, fire-jet traps, a shield/KO system and full sound; the core page is 67.8 KB with no external 3D models, textures or audio. Plays in desktop and mobile browsers without install or login.
- Anti-gravity racing plus gunfights: 3 laps, 6 racers, under 3 minutes a race. Six craft with different main weapons (RED FANG, RAZORFIN, WASP, RIPPER, SKEWER, IRON OX); test fire in the hangar.
- Auto throttle; Shift boost to 540–590+ KM/H with a 16-segment HEAT bar and forced OVERHEAT slowdown; shoot a fire jet's red core to shut it (KRAK!); 7-round magazine with auto reload; empty a rival's shield bubble for a KO; corkscrew sections and Q/E airbrakes; results show times, best lap, hits and KOs. On-screen touch controls on phones.
- Technique 1: two canvases: a Three.js r160 3D canvas rendered at 716×448 inside a 1280×800 window (about 0.56 scale) to cut fill cost, plus a 2560×1600 (2× HiDPI) transparent overlay canvas for speed lines, minimap, speed, heat bar and comic onomatopoeia.
- Technique 2: procedural geometry: craft, airships and track built from primitives; the track extruded along a closed 3D spline with banking from curvature and corkscrew twist; toon shading plus black outlines instead of PBR textures.
- Technique 3: no audio files: all sounds synthesised with the Web Audio API (oscillators, noise, filter envelopes); engine pitch follows speed.
- Technique 4: the Russo One font (SIL licence) is Base64-inlined into the style block so the first frame has the full UI.
