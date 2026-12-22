# ComfyTV README: excerpt

> Source: https://github.com/jtydhr88/ComfyTV (README.md at commit 0e4535b79ccc0faaf1344b79b29edbc620c072d3, 2026-12-13; stars, licence and dates from GitHub search)
> Collected: 2026-12-22
> Published: unknown

> **Note:** ComfyTV is GPL-3.0, so the README is not snapshotted whole; this excerpt paraphrases the facts the wiki cites, keeping names and numbers, with short quotes. Repository metadata at collection: 1217 stars, GPL-3.0, JavaScript, created 2026-06-04, last push 2026-12-14. Same author's related repos at collection: jtydhr88/ComfyArt (733 stars, GPL-3.0, "The open-source, fully local design canvas"), jtydhr88/ComfyReel (270 stars, GPL-3.0, infinite canvas built on ComfyUI), jtydhr88/ComfyUI-qwenmultiangle (1485 stars, MIT).

## Facts the wiki cites

- Tagline: "the canvas-based app that truly belongs to ComfyUI". Turns ComfyUI into a TapNow / LibTV-style canvas app and a full media workbench. Every operation is its own node; results flow downstream. Flow: generate → pick → edit → composite → export, across image, video, audio, music, panorama, 2D layers and 3D. About ~190 stages, each with its own reference page. Documentation at comfytv.org, bilingual.
- Per-node Run: each stage runs on its own, not through ComfyUI's global queue; downstream stages consume the snapshot of an upstream stage's last output, so re-running one node doesn't re-run the chain.
- Project-centric: every output kept with full history, restored on reload.
- Curated workflows under workflows/<kind>/ run against your own local models; import any ComfyUI workflow as JSON, bind inputs in a sidebar GUI editor, per-stage presets, a starred default workflow per stage.
- Subgraphs and third-party plugins work; Bridge nodes connect any plugin; remote ComfyUI machines can be registered as extra runners (Servers tab).
- Built-in asset library (images, video, audio, 3D models), resource library (LUTs, fonts, SoundFonts), prompt fragments; a 9-tab sidebar; @ references in prompts. Optional Eagle app integration: browse, drag to canvas, auto-archive renders with provenance.
- In-node editors: layer editor, storyboard workbench, piano rolls, 3D viewports, scopes; live previews on most video effects. Two looks: classic node shells and an experimental V2 skin.
- 2D layer editor: raster, text, vector shape, fill and adjustment layers, masks, magic wand, non-destructive transforms, PSD import and export; storyboard workbench adds onion skin, timeline playback, animatic / GIF / PDF / ZIP export. The editor engine is its own project, Pentrado.
- Video (~100 nodes): edit (clip, split, concat, scene detect, proxies), colour (wheels, curves, LUT, ASC CDL), keying suite, roto and tracking, compositing (39 blend modes, 57 xfade transitions), FX (glow, god rays, particles, lens effects, old film, glitch…), 360 tools, FX Chain single-pass rendering, scopes, titles and subtitles, speech-to-text subtitles.
- Audio (30+ nodes): dynamics, parametric EQ, loudness normalisation, denoise, convolution reverb (including capturing your own room), stem split into vocals / accompaniment / drums / bass / other built in.
- Music (symbolic): MusicXML score, piano-roll score and MIDI editors, performance rendering, SoundFont synthesizer, chord accompaniment.
- Panorama: 360 viewer, text-to-panorama and image-to-panorama. 3D: Scene3D stage with multi-camera and keyframed camera paths, 3D model generation, geometry workshop, PBR material stage, line art from 3D.
- Director console: shot-by-shot clip timeline where every clip is generated, per-clip transitions, a shared reference cast for cross-shot consistency, content-addressed caching (only changed clips re-render), master timeline with unified film preview.
- Install: clone into ComfyUI/custom_nodes and restart ComfyUI; nodes appear under the ComfyTV category. With ComfyUI Desktop, macOS or several installs, clone into the running instance's custom_nodes by absolute path (read the startup log), check __init__.py is at the first level, then fully restart the backend.
- Agents: an embedded ComfyTV Bot (drives local Claude Code, Codex, Qwen Code or an OpenAI-compatible endpoint; builds nodes, runs workflows, looks at results with vision, iterates); a built-in MCP endpoint at /comfytv/mcp with 51 tools, including editing the native ComfyUI graph; installable Agent Skills (one built in: h3-cinematic-director, for MiniMax H3). MCP and Bot are off by default. The endpoint shares ComfyUI's trust boundary: expose port 8188 carefully.
- Quick tour starts with a Local SD1.5 image workflow and Local LTX I2V video workflow.
- docs/roadmap.md separates what works today from TODO backend workflows not yet built; docs/models.md lists per-workflow model files and download URLs.
