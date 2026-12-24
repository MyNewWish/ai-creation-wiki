# rigby2d开源动画编辑器 (rigby2d, an open-source animation editor)

> Source: https://mp.weixin.qq.com/s/RDXX9Ib9O6n7gJbGAyWV_w
> Collected: 2026-12-24
> Published: 2026-12-24 (WeChat account AI 趣玩日记; image post with caption)

> **Note:** The post's caption is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers.

## Facts the wiki cites

- Framing: 2D skeletal animation usually means Spine, but Spine is a paid subscription with a closed core, and DragonBones has not been updated for years. rigby2d, at 671 stars, is a third option: fully open source under MIT/Apache dual licence, listed on AlternativeTo next to Spine and Live2D.
- Drop in a layered PSD, SVG or Aseprite file and AutoRig builds an editable skeleton (bones, joints, bending meshes, IK) in one step.
- Rigging: weighted meshes, locked points, holes, linked meshes, skins, events, clipping paths; IK, transform, path, physics and slider constraints that don't jump; a 2.5D turn deformer where one handle turns and tilts a head in depth.
- Animation: dopesheet plus Bézier curve editor, onion skin, pose library, retargeting between characters.
- Lip-sync: audio track transcribed locally by Whisper into viseme keyframes, nothing uploaded to the cloud.
- Film workspace: 4K, timecode, animatable camera, film effects (glow, depth of field, motion blur, grading), GPU rendering straight to PNG sequences, WebM with alpha and MP4; every shot of the 0.6 trailer was made in it.
- Nine open-source runtimes: JavaScript, Phaser, PixiJS, Rust, Defold, Unity, Godot, Cocos Creator, Ren'Py, all checked frame by frame against the editor, installed from the Help menu.
- Opens Spine exports (with a migration checker) and DragonBones projects, so output from two Spine AI tools covered in the account's earlier posts can be brought in.
- Restrained AI stance: optional built-in MCP server, connected to Claude Desktop in four steps to read and write project files, but the official line is "by hand or with AI, your choice": the tool serves artists rather than creating for them.
- Zero barrier: rigby2d.com/editor runs in the browser; signed, auto-updating desktop builds for Windows, macOS and Linux.
