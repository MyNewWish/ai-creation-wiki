# AI自写3D引擎：12秒出片接上Live2D (Ashen, a code-only 3D film engine, plus Live2D characters)

> Source: https://mp.weixin.qq.com/s/UiZ_uF_RPvDLBB1ivcKTvQ
> Collected: 2026-12-31
> Published: 2026-12-19 (WeChat account 大鱼读书)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping numbers and names. The article's author rebuilt their own Python + ModernGL prototype before Ashen's source release; its figures are for that prototype, not for Ashen. Repository facts collected 2026-12-31 from https://github.com/nkieswetter/ashen-engine (README): 277 stars, created 2026-12-21, release 0.1.0rc6.

## Facts the wiki cites (article)

- Ashen, a 3D engine, went viral on X in mid-December 2026. Its creator is not a programmer but a film and commercials director of thirty years who, after struggling with AI-written Three.js and Blender scripts, took the AI's suggestion to build a minimal 3D renderer from scratch in Python with ModernGL.
- Official figures: a film of nearly three minutes rendered in 14 minutes, against at least 20 hours the creator would budget in Blender; another demo finished in under seven minutes on a Dell laptop's Intel UHD integrated graphics, offline, with no credits and no discrete GPU. The creator says pure scenes, architecture and objects work now, but shots with real people do not.
- Approach: the whole 3D world is compact procedural code and GLSL shaders, no external model files, no path tracing. Traditional 3D pipelines were designed for people clicking, not for models writing code; AI-written Blender scenes run to thousands of lines and break with API versions.
- The author's prototype on an Apple M4: a harbour scene with over 60,000 triangles and thirteen 1K relief normal maps all generated in code; 720p at 351 frames per second on M4 integrated graphics.
- Code-only 3D's advantage over video models is locked coordinates: change rain, light, wind or camera and the lighthouse stays put. Four 720p stills in different states took under half a second total.
- Characters via langcore-live2d-studio's Physics3 damped pendulum chains and 4×4 cubic Bézier FFD: share the same 3D pinhole camera projection (foot-sliding residual 0.0 pixels); feed the same sea-wind parameter to hair and clothing chains while locking the FFD bottom row to the ground; relight the character per scene and add a foreground rain layer.
- A 12-second 720p hybrid clip rendered in 11.4 seconds (31.7 fps) locally; a local director panel switches 16 combinations of light, weather, wind and camera.
- Limits: complex organic creatures, detailed faces and realistic cloth folds don't work. Suited to architecture, bays, city nights, sci-fi devices and product demos, plus stylised 2D or Live2D characters. "Video models draw blind boxes; code 3D builds a set."

## Facts the wiki cites (repository README)

- Ashen is a free 3D filmmaking engine for Windows: you direct the shot, your AI writes the code, your PC renders the film. Created and directed by Nick, with AI-assisted development.
- Give a trusted local assistant the repository link and your idea; with permission it reads the README and ONBOARDING.md, explains waits and asks before downloads, installation, graphics checks or a full film.
- Starter films: Through the arch (eight seconds in Full HD over a stone bridge into a burning city; Core plus Bridge kits) and A quicker sunset (five seconds, Core alone).
- Windows 0.1.0rc6: Core is 2,677,544 bytes, Bridge is 72,111,117 bytes; allow 1 GB for Core or 5 GB for both; Windows x64, compatible graphics, 64-bit Python 3.14; built-in graphics can work. Compare each ZIP's SHA-256 with the owner's independent fingerprints.
- No account needed; once prepared, editing, making and playing films works offline.
- Licences: Apache-2.0 covers eligible original software and guide text; CC BY 4.0 covers the named pictures and textures; USGS terrain and separately installed dependencies have their own terms (see WHAT_CAN_I_DO.md in each download).
