# Astra 3D Studio (0xCodez/astra-3d-studio) — README excerpt

> Source: https://github.com/0xCodez/astra-3d-studio (README.md at commit 5bcce5b57e8434bf8b8678474783c2036f58b2b3, committed 2026-12-18)
> Collected: 2026-12-19
> Published: Unknown

> **Note:** The repository had no LICENSE file at collection, so this file keeps an excerpt of facts, paraphrased, with names and numbers verbatim. Star count not collected.

## Facts

- "An agent-ready 3D workshop": brief a scene in one sentence, study light, materials and physics, then build and render it in Three.js, Blender or Unreal Engine.
- Five studies, each runnable locally with notes on how it was built, what to change and how to check it: Meridian No. 7 field lens (optics and materials; Blender Cycles → GLB); Vesper opal lamp (light; Three.js); Valley Station bell (physics and sound; Three.js + Web Audio); Meridian silk standards (cloth and motion; Three.js); Brass gallery (scene assembly; Unreal Engine 5 → GLB). Every study ships final, clay and wireframe passes.
- Requires Node.js 22.12+ or 24+. `npm run doctor` reports which tools are available; `npm run brief -- "<sentence>" --slug <name>` copies a scene template into `work/<slug>/` with a calibration gyroscope, the original request and a review checklist — it runs no language model; the generated BRIEF.md is given to a coding agent. `npm run render` captures proofs.
- Three.js scenes are deterministic: `?t=<seconds>` gives the same frame every time, `?pass=final|clay|wire` switches passes, `window.__frameReady` signals capture. Blender: headless bpy scripts build the studies and export GLB. Unreal Engine 5: a Python bridge plans the map without the editor and builds it in a fresh content-only project through an editor commandlet.
- Field notes walk through six moving objects in Highwater (highwater-jade.vercel.app), a browser game built with the same methods.
- "You set the goal and approve the result"; the local CLI creates scene files and the review checklist; you choose which agents to involve.
- The README lists a "50-Tool Stack" of repositories (tools used, optional extensions, research references), e.g. HyperFrames, Remotion, Manim, Motion Canvas, MoviePy, each with its licence.
