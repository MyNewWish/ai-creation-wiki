# cinecode (sarpstar): an agent skill that renders films from code

> Sources: sarpstar, cinecode GitHub README (English edition), collected 2026-12-20; AI开源无界 (WeChat), 又一个神级 Skill：不靠视频模型，一句话让 AI 靠代码渲染出一部动画片, 2026-11-18
> Raw: [cinecode-readme](../../raw/ai-video-creation/cinecode-readme.md); [2026-11-18-cinecode-skill-renders-animated-films-in-code](../../raw/ai-video-creation/2026-11-18-cinecode-skill-renders-animated-films-in-code.md)
> Updated: 2026-12-27

## Overview

cinecode is an MIT-licensed skill for coding agents, by Sarp Yıldız, with Turkish as its first language. Its tagline is "Films written in code.": you bring the idea and the taste, and the agent writes the script, builds every frame in code, designs the sound and hands you a finished MP4. It calls no video model.

It covers short films, long YouTube documentaries and explainers, ads and product films, vertical social explainers and music videos. The README recommends Claude Code and supports Cursor, and users also run it in Codex and Antigravity.

The WeChat article counted 2600 多 stars and 400 多 forks about two weeks after release.

## How a film is made

- **The film is a web page.** In Quick mode the whole film is one self-contained `film.html`.
  - Scenes are functions of time, drawn in Canvas 2D or three.js.
  - Headless Chrome captures the frames.
  - Web Audio renders the sound offline, and ffmpeg muxes everything to MP4.
- **Deterministic.** Every frame is a pure function of time, so re-renders are identical. There is no regenerate-and-hope, and editing one shot leaves the others untouched.
- **Cost.** The picture has no model cost, so tokens go only to the script and the code.
- **Narration.** Uses your own Gemini key (free tier), ElevenLabs, or a free Turkish voice.
- **Requirements:**
  - Node.js 22+, Python 3.9+, ffmpeg and Chrome;
  - a GPU that Chrome can use;
  - a few hundred MB of disk for Quick mode, or a few GB per film in Film mode.
- **Built-in rules:**
  - the first 2 seconds must move from frame 1, which is measured;
  - every downloaded file gets a licence row;
  - the agent checks small contact sheets instead of full frames, to save cost;
  - the master is set to −14 LUFS.

## Two modes

| | Quick mode | Film mode |
|---|---|---|
| Length | up to about 3 minutes in one session | longer films, documentaries of ten minutes and more |
| Steps | a few questions → text plan (second-by-second beats + director card) → stills of two scenes (the opening and the one least like it) → low-res draft → up to 2 revision rounds → final | six-question interview → roadmap → whole script → style frame → animatic → render, sound, final |
| Approvals | about 3 | about 6–8 stage by stage, about 3 straight through |
| Picture | one `film.html`, Canvas 2D or three.js | three.js scenes with eight look presets |
| Agents | one main chat; helpers only for checks and narration | helpers in parallel for sound, narration, research, review and chapters |

A second choice, the purpose, decides the kind of film:
- **Cinematic film:** shallow focus, grain and an operator's inertia.
- **Ad and product:** a specificity and competitor test, brand fonts and colours, and 9:16, 1:1 and 16:9 versions.

## Distinctive pieces

- **Ideas crossed with the world.** The agent crosses your idea with a random real thing (a museum piece, an animal, a space photo) and checks each suggestion against your earlier films, so ideas don't repeat.
- **Eight look presets.** Cinematic realism, anime/cel, pastel storybook, claymation, papercut/collage, retro/VHS, glossy commercial and hand-made ink. There are also 58 style recipes, 51 of them from lemo-opuscar (MIT).
- **A named camera vocabulary.** Each shot's camera is one line, e.g. "dolly in, 3 s, slow ease-in-out, toward the figure".
- **Voice treatment.** Narration never goes out as the raw engine voice. It is placed in a medium (close, tape, radio…) and a space.
- **Music videos.** The song's beat grid is measured, cuts land on bars, and each lyric line gets one picture.
- **Like this video, but different.** A reference video's form (cut lengths, tempo, palette) is measured, and a new film is made on that form, never from its frames.
- **Series formats.** Save a film's format, and the next episode changes only the idea.
- **Guard hooks** stop the agent from going past an approval point. They run only in Claude Code. In Codex the article's workaround is to tell the agent up front to wait for approval before long steps.

## Reported results

- **The author's example.** A seven-word prompt for a 45-second Matrix tribute needed only a choice between proposals and one revision note.
- **The article writer's Codex test.** A request for a 30-second classic cat-and-mouse cartoon, with sound effects only, gave a 30-second MP4. The characters are the AI's own interpretation, not the original animation.

## Caveats

- **Not a video-model replacement.** Photorealism, portraits and physical texture still need video models. cinecode's strengths are editability, repeatability and batch work: product films, recurring series and explainers.
- **Usage grows with length.** The longer the film, the more time and agent usage it takes.
- **Turkish first.** Free voices and font checks are Turkish-first. English narration goes through Gemini or ElevenLabs.

## See Also

- [MotionHarness](motionharness.md): motion-graphics workbench where the agent writes the scenes in code
- [huashu-art-motion](huashu-art-motion.md): art-style animation drawn in code by an agent
- [Story to Hand-drawn Video](story-to-handdrawn-video.md): a Remotion-rendered skill
- [OpenMontage](openmontage.md): agent-orchestrated video production
- [Free repos for a code-built film studio](free-repos-film-studio-list.md)
- [Papercraft](../ai-3d-and-motion/papercraft.md): another deterministic three.js-to-MP4 skill
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [shuohao-skills](shuohao-skills.md): short-drama skills whose quality gates are code
- [Popost](popost.md): remake viral videos and carousels as editable HTML projects
- [lemo-animi](lemo-animi.md): one-line stop-motion shorts; image sheets animated in code, no video model
- [earshot](../speech-and-voice/earshot.md): film and motion SFX rendered in code, plus soundtrack listening
- [Cinetic](cinetic.md): MIT motion-design skill/plugin; agent turns a brief into a launch film with music, plus the editable code
- [NVIDIA nano-code2video](nano-code2video.md): lean-code skill for agent-made 3D films (Blender, Three.js, GLSL, C++); 68.7% fewer tokens in NVIDIA's 23 comparisons
- [explainer-video](explainer-video.md): 133 YouTube-explainer styles rendered in pure Three.js/Canvas code, 16:9 and 9:16
