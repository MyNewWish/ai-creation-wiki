# AI Motion Studio: 38 open-source video, 3D, CAD and audio tools routed for coding agents

> Sources: gmidave/ai-motion-studio GitHub README and AGENTS.md, collected 2026-12-31; WeChat image post "AI Motion Studio一人成片", 2026-12-31
> Raw: [ai-motion-studio-readme](../../raw/ai-video-creation/ai-motion-studio-readme.md)
> Updated: 2027-01-01

## Overview

**AI Motion Studio** (gmidave/ai-motion-studio, MIT for its own files, 725 stars at collection) turns Codex, Claude Code or Cursor into a **motion graphics, 3D, VFX, editing and audio studio**. It doesn't bundle the 38 tools it covers. Instead it gives your agent a **control plane**:

- **Routing rules** (`AGENTS.md` / `CLAUDE.md`): a table that maps each kind of shot to an engine and the skill to read.
- **6 skills:**
  - motion graphics;
  - 3D and CAD;
  - AI video and Gaussian splatting;
  - editing and export;
  - captions;
  - voice and audio.
- **A modular installer** (`setup/install.sh`) with profiles, so you start with 3 tools instead of 38.
- **7 starter templates:** HyperFrames, Remotion, Three.js, Manim, Motion Canvas, Tone.js, and CadQuery/trimesh.
- **4 pipelines:** mastering, auto-captions, background cut-out with compositing, and GLB mesh inspection.
- **A Blender MCP config** for prompt-driven modelling and rendering.

## Start small

**Rule #1:** begin with **HyperFrames + Remotion + FFmpeg**, and add **Blender MCP + Three.js + TRELLIS** only when you need 3D.

```bash
./setup/install.sh --check   # see what's already installed
./setup/install.sh core      # HyperFrames, Remotion check, FFmpeg check
```

| Profile | Adds | Hardware |
|---|---|---|
| `core` | HyperFrames, Remotion, FFmpeg | CPU |
| `motion` | Manim, MoviePy, Motion Canvas | CPU |
| `3d` | Blender MCP, trimesh, Open3D, CadQuery | CPU (Blender for rendering) |
| `ai-3d` | Nerfstudio, gsplat, and setup steps for TRELLIS, TripoSR and InstantMesh | NVIDIA GPU |
| `ai-video` | rembg, and setup steps for ComfyUI and Wan2.2 | NVIDIA GPU, 12–24GB+ VRAM for Wan2.2 |
| `editing` | yt-dlp, whisper.cpp, LosslessCut and OpenCut | CPU |
| `audio` | Demucs, and setup notes for Chatterbox, AudioCraft and Fish Speech | CPU / GPU |

**How it routes some common jobs:**
- **Product demo or title cards:** HyperFrames or Remotion.
- **Maths explainer:** Manim or Motion Canvas.
- **Browser 3D turntable:** Three.js with model-viewer.
- **Photoreal flythrough:** Blender MCP.
- **Image to 3D:** TRELLIS, TripoSR or InstantMesh.
- **Commercial-safe splats:** gsplat with Nerfstudio and SuperSplat.
- **Word-level captions:** whisper.cpp.
- **Score and stingers:** Tone.js.

**Every final video is mastered** at 60fps, `yuv420p`, `+faststart` and **-14 LUFS**, then checked with `ffprobe` before the agent reports it done.

## Licence traps it flags

The repo's own scripts, templates and skills are MIT. Upstream tools are installed from their official sources and keep their own terms:
- **Remotion:** free only for individuals and companies of 3 or fewer people; larger firms need a Company License.
- **Original 3D Gaussian Splatting (Inria):** non-commercial. Use **gsplat** (Apache-2.0) instead.
- **AudioCraft (MusicGen, AudioGen):** MIT code, but **CC-BY-NC-4.0 weights**.
- **Hunyuan3D-2:** its licence **excludes the EU, UK and South Korea**.
- **Fish Speech:** revenue caps and limits on hosted services.
- **LYGIA shaders:** non-commercial, with a 30-day commercial trial.
- **Copyleft (GPL/LGPL):** ComfyUI, Blender MCP (v2.4+), MeshLab, OpenSCAD, LosslessCut, FreeCAD and FFmpeg. Run them as external tools.
- **Unmaintained:** Chatterbox (since August 2026) and the original Demucs. Use the adefossez/demucs fork.

## How it compares in this wiki

It's the widest "tool router" here. [OpenMontage](openmontage.md) is an end-to-end video agent. [Free repos for a film studio](free-repos-film-studio-list.md) is a similar curated list, with no installer or routing.

## See Also

- [OpenMontage](openmontage.md)
- [Free repos for a film studio](free-repos-film-studio-list.md)
- [Seven agent skills for explainer and motion video](seven-video-ai-skills.md)
- [mcp-for-blender](../ai-3d-and-motion/mcp-for-blender.md)
- [TRELLIS.2](../ai-3d-and-motion/trellis-2.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [Five free tools that save video-model credits](five-free-tools-without-video-models.md): claymation (clay stop-motion in code), china (open viral-film workflow), EasyGame (18-platform mini-game publishing), cpp-motion-guide, LocAvatar
- [TinyASR](../speech-and-voice/tinyasr.md): Telegram's offline speech-to-text, ~30–38 MB per language, 75 languages, Apache-2.0; weak on English meetings
- [OpenDirector](opendirector.md): Apache-2.0 model-neutral video workbench where you and your agent edit the same project (Chat/Canvas, CLI, MCP, local models)
- [Ashen](../ai-3d-and-motion/ashen-engine.md): free code-only 3D film engine for Windows (Python + ModernGL, procedural scenes and shaders, runs on integrated graphics); no realistic people yet
- [raea](raea.md): agent-written TypeScript scenes rendered on your GPU for videos, ad versions, 3D and games; FSL licence (no competing products)
