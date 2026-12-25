# Cinetic (Leonxlnx/cinetic): README and CHANGELOG snapshot

> Source: https://github.com/Leonxlnx/cinetic (README.md and CHANGELOG.md sections 3.0.0 and 2.0.0, at commit 3f7836b, 2026-12-19)
> Collected: 2026-12-25
> Published: repository created 2026-09-28

> **Note:** MIT, so the README and the two latest CHANGELOG sections are snapshotted with image tags and the sponsor badge dropped. GitHub metadata at collection: 12506 stars, 780 forks, created 2026-09-28, last push 2026-12-19; plugin.json version 3.0.0. Description: "Cinematic launch films and motion design from code, directed by your coding agent."

---

## README.md

<h1 align="center">
  <a href="https://raw.githubusercontent.com/Leonxlnx/cinetic/media/cinetic-v3-launch.mp4">
  </a>
</h1>

<p align="center">
  <a href="https://raw.githubusercontent.com/Leonxlnx/cinetic/media/cinetic-v3-launch.mp4"><b>Watch with sound</b></a> · 60 seconds · 1080p60 ·
  <a href="https://github.com/Leonxlnx/cinetic/blob/media/cinetic-v3-launch.en.vtt">Captions</a> ·
  <a href="https://github.com/Leonxlnx/cinetic/blob/media/cinetic-v3-launch.credits.md">Credits</a>
</p>

<p align="center">
</p>

**Cinetic v3** is a motion design skill for coding agents. Give your agent a brief for a launch, a feature demo, a product update or an explainer. Cinetic Studio helps it write the script, animate the artwork, cut to music and check the export. You get the film **and the code to change it**.

This one-minute showcase was made with Studio. The clips are examples of films you can make.

<p align="center">
  <a href="#install-studio">Install Studio</a> ·
  <a href="examples/jump">Try the edit</a> ·
  <a href="examples/launch">Study the cut</a> ·
  <a href="docs/studio.md">Field guide</a>
</p>

## Install Studio

Choose one installation method. For the standalone skill, run this in your terminal.

```sh
npx skills add Leonxlnx/cinetic --skill cinetic-studio
```

Or copy [`skills/cinetic-studio`](skills/cinetic-studio) into your agent’s skills directory. The [v3 download](https://github.com/Leonxlnx/cinetic/releases/tag/v3.0.0) contains the same folder as a ZIP and a `.skill` file. Pick one. Keep the folder name and contents intact.

### Codex and Claude Code plugins

Both plugins include Studio and the [Cinetic 2 Remotion kit](docs/setup.md). For new films, ask your agent to use Cinetic Studio. Existing projects can continue using `cinetic`.

**Codex CLI** · Run these commands in your terminal.

```sh
codex plugin marketplace add Leonxlnx/cinetic
codex plugin add cinetic@cinetic
```

**Claude Code** · Run these commands one at a time inside Claude Code.

```text
/plugin marketplace add Leonxlnx/cinetic
/plugin install cinetic@cinetic
```

### Rendering locally

**Tools** · The direction guides work with your renderer. The bundled local tools use Python 3.10+ and FFmpeg with libx264 and ffprobe. For the full set, run this in the film project’s Python environment.

```sh
python -m pip install numpy scipy skia-python uharfbuzz opencv-python-headless
```

[Setup details and first commands](docs/studio.md#start-small) · [Read the skill](skills/cinetic-studio/SKILL.md) · [Using your own renderer](skills/cinetic-studio/references/tools.md) · [What’s new](CHANGELOG.md)

## Inside the launch film

**Change one word at 00:46.** In [the Jump example](examples/jump), change `ink = "Cobalt"` to `ink = "Coral"`. Render a single frame to check the palette, then watch the word jump and scatter ink across the page.

**See how the cut works.** [Follow the edit map](examples/launch) to rehearse the copy, inspect a handoff frame by frame or listen for the moment the drawing hits the paper. For a seamless animation, try [the four-second loop](examples/loop).

## Try a brief

> Use $cinetic-studio to make a 20-second feature film for our translator. Show how the same invitation changes when you write to a friend instead of a new client. Deliver the movie with music, sound effects, credits and editable source.

A good cut can leave “Zeit?” still while “Haben Sie” becomes “Hast du”. The viewer sees formal German become familiar in one glance. The product only needs to open long enough to show how to change the tone.

> Use $cinetic-studio to explain why we don’t see a solar eclipse every month. Show me what the Moon’s shadow does. Make the answer clear without sound.

> Use $cinetic-studio to make a launch film for our page editor. Use the river in our brochure to show how the new text wrap works.

Studio can start without a reference. If you have one, tell the agent which moment to study. It can compare the timing and movement in local files while building original artwork. The default landscape format is 1920 × 1080 at 60 fps. Specify another size or running time in the brief.

## Inside v3

| Creative decision | What Studio gives the agent |
| --- | --- |
| What should move first? | [Launch direction](skills/cinetic-studio/references/launch.md) and a [timed script rehearsal](skills/cinetic-studio/references/tools.md#play-the-words-before-there-is-a-movie) |
| What stays in place through a cut? | [Lettering and motion](skills/cinetic-studio/references/type-and-vfx.md) with measured baselines, outlines and spacing |
| How can one shot become another? | [Eight compositing effects](skills/cinetic-studio/references/effects.md) with runnable examples, masks and timing |
| Which score works with the picture? | [A local listening room](skills/cinetic-studio/references/tools.md#listen-against-one-picture) for matching levels, switching tracks and checking effects alone |
| Where does the edit slow down? | [Pace review](skills/cinetic-studio/references/effects.md#review-the-weak-seconds), [side-by-side playback](skills/cinetic-studio/references/tools.md#compare-two-moments) and [export checks](skills/cinetic-studio/references/tools.md#review-a-delivered-file) |

### See the effects in motion

From a checkout, render a silent test and a contact sheet with the optional dependencies installed. These commands write to `out/` in the current directory.

```sh
python skills/cinetic-studio/scripts/fx_preview.py --sheet out/FX.png --movie out/FX.mp4
python skills/cinetic-studio/scripts/tempo.py out/FX.mp4 --out out/pace.json --tail 1
```

Try `tempo.py` on a rough cut next. Play the quietest passage against the busiest one. Decide whether the viewer needs that pause before trimming it. [Explore the field guide](docs/studio.md) for worked examples.

## Contributing

Run `python evals/studio.py` to test an isolated copy of Studio, including the compositor, lettering, audio comparisons, encoding and export review. Add `--pack cinetic-studio.zip` to save the tested folder at a new path. CI also checks the existing Remotion kit. [Development notes](docs/studio-previews.md) cover the seven previews. [Release checks](docs/release/README.md) explain how to build and verify the downloads locally.

## License

[MIT](LICENSE) © 2026 Leonxlnx. The Studio sound catalog links to recordings under their own terms. Check the license for each recording and include any required credits with your film. The launch film and its third-party assets are separate from the skill package.

---

## CHANGELOG.md (3.0.0 and 2.0.0)

## [3.0.0]

**Cinetic v3 brings motion design to coding agents.** Start with a brief. Studio helps the agent plan a sequence, animate the artwork, time it to music and check the export. You get a movie and an editable project.

[Watch the one-minute launch film](https://raw.githubusercontent.com/Leonxlnx/cinetic/media/cinetic-v3-launch.mp4) · [Film credits](https://github.com/Leonxlnx/cinetic/blob/media/cinetic-v3-launch.credits.md) · [Guide](https://github.com/Leonxlnx/cinetic/tree/v3.0.0/skills/cinetic-studio)

At 00:46, one word in the code changes the ink from cobalt to coral. [Try the same edit](https://github.com/Leonxlnx/cinetic/tree/v3.0.0/examples/jump) with three ink palettes. [Explore the timing](https://github.com/Leonxlnx/cinetic/tree/v3.0.0/examples/launch) with the edit map and sound cues from the film.

```sh
npx skills add Leonxlnx/cinetic --skill cinetic-studio
```

Ask your agent to use `$cinetic-studio`. You can also install [the Codex or Claude Code plugin](https://github.com/Leonxlnx/cinetic/tree/v3.0.0#codex-and-claude-code-plugins). For a manual install, extract `cinetic-studio.zip` into your skills directory. The `.skill` file has the same contents. Existing React and Remotion projects can keep using `cinetic`.

### What changes in v3

- **One portable folder.** The Studio skill works with the renderer you choose. Start with a brief alone or study timing in a local reference clip.
- **Eight compositing tools.** Drive a transition with an actual contour, match two shots on a pixel grid, move ink between shapes or carry a moment of light across a cut.
- **Type in motion.** Shape the words, hold a shared phrase in place and measure the space around each moving element.
- **Sound and picture together.** Compare two scores at the same loudness. Use an attack in the recording to move the picture. Keep the sources and credits with the film.
- **Review the export.** Find stretches that lose momentum, check when each line can be read and verify the decoded frames, audio and color.

The command-line tools use Python 3.10+ and FFmpeg. Optional packages are listed in the [setup instructions](https://github.com/Leonxlnx/cinetic/tree/v3.0.0#install-studio). Music and effects listings point to their original sources. Check the terms for your use before publishing.

## [2.0.0] - 2026-11-29

cinetic 2 is a rework. The gap between a template video and a launch film by a top studio is direction, not effects, so the skill now gives the agent a director's method, a kit and a motion library that look premium by default, tools that measure every frame, and a stated bar, and gets out of its way.

### Changed

- `SKILL.md` is a director's playbook: nine qualities (a story, not a feature list; a new beat every 0.8-2.2 s; one world; joins that carry the subject as one move; always in motion and smooth; type as an event; the real product, premium; one thing at a time in a designed world; sound designed with the picture), an eleven-step default path (project, brief, story, concept, devices and beats, world, build, look, polish, sound, final), the kit at a glance and hard rules, each linked to the reference that owns its numbers.
- Story first: a five-line story (who, what it costs today, the turn, three to five steps, the payoff) comes before a concept picked from a menu of sixteen; a launch film runs 30-45 s by default (up to 60 s), and `references/formats.md` gives loops, logo stings, vertical teasers, feature updates, explainers, brand films and series openers their own lengths, sections and endings.
- Every join carries the thing being watched; a hard cut lands only on a musical event with both sides moving; never a cross-fade or an empty frame. The join test is written into `BEATS.md` before the final.
- Motion: always in motion and smooth. Exponential and log-space curves, landings with a tail of 12-20 frames, moves placed by transform so nothing steps in whole pixels, no linear ramp, no one-frame pop, no dead stop and no dead hold; `frames.mjs check` fails a film with more than 15 still frames in a row or more than 15 % of its frames still. Designed moves carry the film (one every 3-4 s), and no entrance is used more than twice.
- Pictures: the world is designed in code; a photograph appears only when the user gave it or it is the product's content, and only when it passes a stated bar (sharp at its size, the exact subject, one grade, good with no text on it). Never stock as wallpaper, never a generated image, never a plate or card laid over a picture to make text readable; a card is real interface or it is gone.
- One thing at a time: a shot has one subject and one thing to read; interface is one component, large enough to read on a phone, built in steps; the frame cuts only a lone giant word or one component in close-up, never two sides.
- Type follows `references/type.md`: one sans voice (Inter with its display optical size), weight 430-550, sentence case, sized by word count, one line on screen at a time, emphasis by colour in at most two statements, serif only as a brand's own voice (Newsreader replaces Instrument Serif), no eyebrows, no uppercase mono labels.
- Palettes: the accent's hue comes from the product's own object (three candidates in `BRIEF.md`), on a tenth of the frame or less; no purple, no green, no purple-to-blue gradient; clean flat grounds with no vignette and no grain on a flat colour.
- Endings follow the format: in launch and feature films the lockup lasts at most 2.5 s and grows out of an object on screen, the claim gets its reading time, and claim and lockup take at most a fifth of the film; no sound effect on the ending.
- `references/taste.md` holds the never list, the tells of generated video, a 20-point rubric scored on full-size stills, join images and strips (one open bug caps a film at 14; the final needs 17), and a required polish stage: at least two motion passes and two passes of the polish loop.
- References are organised by what moves (`motion/text`, `entrances`, `exits`, `turns`, `camera`, `cards-ui`, `imagery`, `effects`) beside `film-grammar`, `formats`, `worlds` (fifteen graphic languages), `type`, `taste`, `sound-design`, `library`, `kit`, `assets`, `rendering` and an `INDEX` of every section.
- The sound catalogue is dry and judged: every bell, chime, glass, coin, riser and trailer hit is in its `rejected` list and `sfx.mjs get` refuses them; no air whoosh plays an interface role; clicks sit under the film's peak; the music shortlist is ordered by mood; `sound-design.md` is rewritten from measurements.
- Requirements drop to Node 22 and ffmpeg: no Python and no HyperFrames path.

### Added

- `kit/`: one Remotion project every film starts from (`new-film.mjs`), with `src/kit/` modules for motion (house curves, `approach`, `settle`, `chain`, `follow`, `live`, `logMix`, `accel`, `carry`, `logScale`, a stepped clock), type (`Words`, an append `Build` that glides to its new centre, `Swap`, `SlotLine`, `Typing` at a human pace, `Scramble`, `Odometer`, `Marker`, `Output`), a 3D `Camera` with `At`, world pieces (`Ground`, `Box` with content on its faces, `DepthStack`, `Defocus`, `GlassPanel`, `softShadow`), product UI (cards, windows, chat, input bar, terminal, `Relay`, `LockSwap`, `Wall`, `Phone`, `Laptop`, a real pointer), turns (`Iris`, `Tiles`, `Pixelate`, `Push`, `ZoomThrough`, `Flood`), imagery (`Photo` with one grade, `TextWindow`, `Compare`, `Selection`), 3D hero objects (`GLView`, `softStudio`), real marks (`Brand`, `BrandTile`, `AppIcon`, Lucide `Icon`) and sound locked to picture (`Cues` landing each transient on its frame, `Music` with an entry frame, ducks and breath gaps, `db`, a beat grid).
- The motion library (`kit/src/kit/library/`): 192 finished pieces in nine categories (type 43, turns 23, effects 21, camera 11, interface 35, host screens 7, objects and marks 26, grounds 12, design presets 14), one file a piece, each with what it is, its numbers and its caution; sizes come from the frame's short side, so pieces hold in vertical films. `references/library.md` picks pieces by job (openings, statements, joins by what they carry, the product at work, numbers, pictures, camera, effects, looks, the spectacle, the lockup), and one `library-*.md` a category documents each piece's props. A reel a category (`--film library-type`, `library-turns`, ...) plays every piece by name.
- The library's catalogue (`catalog/<category>.ts`): category, purpose, subject, mood, length, what it looks like, when to use it, its caution and its reel frames. `frames.mjs library` finds pieces by `--category`, `--purpose`, `--subject`, `--mood` or free words; `--show <Name>` prints a piece in full with its required and optional props and its import line; `--strip <Name>` renders its frames. `scripts/library-docs.mjs --check` and `scripts/library-props.mjs --check` (both in CI) fail when the docs, catalogue, exports and reels disagree or a usage line names a prop a piece lacks.
- `frames.mjs`: a 36-frame storyboard in one still (`--safe` outlines the 8 % margin), full-size stills, half-size previews, `final` (picture, sound and loudness to -16 LUFS in one pass), silent parts plus `audio` plus `mux` for long films, `strip` for consecutive frames of a moment, and:
  - `joins`: every join of a film at real size, every frame of the move from 2 frames before to 4 after, read from the film's exported `JOINS`; `--file` cuts the same images from the rendered file;
  - `motion`: every frame of a rendered file measured for cuts, pops, dead stops, hard starts from rest, stepping, stillness and settling tails, with a chart;
  - `check`: pace, still runs, empty frames, crowding (an `air` line), stretches cut on two sides, unpainted regions, the ending, a bed that runs out, a silent file whose film plays sound, and which library pieces the film uses; `--format loop|sting`.
- `sfx.mjs`: the judged effects catalogue by role (Mixkit and Kenney CC0), `shortlist --mood` and `music` for 39 licensed tracks measured for tempo, start point and energy, `analyze`, `fit` (where to start a track so the film's main hit lands on a beat where the music lifts; `--enter` for a late bed), and `credits` with licence links.
- Real marks: `Brand` draws each company's current full-colour mark; 51 marks ship with the kit, `logos.mjs get` fetches others with their source and licence recorded, and `logos.mjs verify` lists any one-colour fallback a film shows.
- A scaffolded project records the kit version it came from (`cinetic-kit.json`).
- Five worked films in `kit/src/films/` (`brief`, `forge`, `fieldnote`, `lumen`, `inkwell`). They are older than the rules above: read them for how the kit is wired, not as a standard (`SKILL.md` says what to take from each).

### Removed

- The house scene bank, the film templates, the deal, the numeric gates and their Python scripts, the HyperFrames starter and the audio-analysis kit path. They remain in the git history and in release 1.5.1.
- `shake`, `Flash`, `Aura`, `Field` as a ground and the typing `burst` are deprecated (`references/kit.md` lists what to use instead).

