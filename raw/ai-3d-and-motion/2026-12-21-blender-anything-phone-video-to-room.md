# 手机拍个房间的视频，Blender Anything 就能帮你 1:1 复刻。 (Film a room on your phone and Blender Anything rebuilds it 1:1)

> Source: https://mp.weixin.qq.com/s/_4kxV3IigJvW2f8PaN4vGw
> Collected: 2026-12-22
> Published: 2026-12-21 (WeChat account 王二AI)

> **Note:** The full article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. Its 17 images were not transcribed.

## Facts the wiki cites

- blender-anything is an open-source Skill; in under five days it got 1600+ stars on GitHub. Example: walk slowly around a room holding a phone, record a 33-second video, and send it to Claude Code.
- In the comparison, the phone footage and the Blender render look almost the same; wireframe and grey-model views show every piece of furniture is an editable 3D model (e.g. select the hanging egg chair, move it, change its material or relight).
- Common image-to-3D generates a model from one picture; blender-anything measures first, then models.
- The repository has two samples with real dimensions: a night room with a crescent LED strip on the wall and floor tiles, and a sunny courtyard with red brick walls and a dark green door.
- From video alone only relative proportions can be computed; real size needs one known dimension, e.g. a 60 cm floor tile or a two-metre door.
- With a robot vacuum, screenshot its floor-plan map from the app and send it with the video; the article states the error is no more than 5%.
- An iPhone or iPad with LiDAR, or a RealityScan model, can also be supplied; against a professional survey instrument, iPad LiDAR wall-to-wall distance error is typically about 2.2 cm; RealityScan can also provide per-frame camera positions.
- Install: Blender 5, ffmpeg and Python 3.10+, then in Claude Code add the plugin marketplace and install blender-anything. The agent creates a virtual environment in the project for dependencies. No Blender MCP is needed: scripts call Blender in the background without a window and without touching the project you have open. Other skill-capable agents can load it, but the author has only tested Claude Code with Opus 5.5.
- Not one-click: the agent repeatedly marks points, checks errors and redoes work; a detailed room often takes over an hour. Good at interiors, shops, streets, courtyards and boxy furniture; poor at trees, terrain, water, crowds, mirrors and glass walls, which suit photogrammetry or Gaussian Splatting.
- Under the hood: a workflow handbook plus local Python scripts. Flow: extract frames, mark points, solve cameras, model, match light, compare footage and render side by side, redo.
- Frame extraction: the source adds a round-up parameter so ffmpeg's default does not pull frames 0.1 seconds late. The script reads the video's capture time and reminds the agent to convert UTC to local time before judging the light source (e.g. footage shot after 4 a.m. cannot be lit by the sun however bright).
- Marking: the script picks clear, overlapping frames and overlays a grid with a line every 100 pixels and coordinates around the edge; small anchors such as wall corners and screws can be zoomed with a ruler drawn alongside.
- Solving: a script depending only on NumPy solves every frame's camera position, focal length and lens, plus floor tiles and walls, in one optimisation problem. Unmarked small objects are located by triangulating sight lines from several frames.
- Light matching: Blender first outputs a raw render with no grading; a fitting script spreads very bright areas outward at several blur levels, iterating 12 rounds, to compute each frame's exposure and glow. Then the white ceiling calibrates light colour temperature, then large wall colours are compared; because walls reflect onto each other, each correction applies only two thirds of the suggested value, then re-renders and measures again. Finally the script makes a side-by-side comparison sheet and the agent fixes items one by one.
- Practical details in the build scripts and handbook: the wall LED strip emits in one direction only; cushion inflation pressure about 1.2.
- Every object built must be labelled as measured or guessed, and an evidence list is output.
- If you edit the .blend yourself (move furniture, change materials), before the next overwrite the agent snapshots old and new files, compares object positions, meshes and materials, and keeps your manual changes.
