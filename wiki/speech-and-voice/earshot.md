# earshot: sound effects and listening for coding agents, rendered in code on the CPU

> Sources: Leon Lin, earshot GitHub README and repository metadata, collected 2026-12-22; 逛逛GitHub (WeChat), "2600 赞的 GitHub 项目，给 AI 装上耳朵。", 2026-10-25
> Raw: [earshot-readme](../../raw/speech-and-voice/earshot-readme.md); [2026-10-25-earshot-ears-for-ai](../../raw/speech-and-voice/2026-10-25-earshot-ears-for-ai.md)
> Updated: 2026-12-24

## Overview

earshot (Leonxlnx/earshot, MIT, Python) gives a coding agent the **sound effects** it cannot hear itself. The agent asks in plain words, for example three variations of a footstep on gravel, and earshot renders new takes **in code, on the CPU, without an audio-generation model**.

It also **listens**: it describes any sound file in words and numbers, so the agent can check and revise. It is aimed at agents such as Claude Code that build interfaces, games and films.

It grew fast. The WeChat article, written in late October about an early version with 252 effects, counted nearly 3000 stars after 3 days. At collection it had **7658 stars** and was at version 1.0.

## Making sounds (`earshot make`)

- **Catalogue.** It has **922 designs in 384 families**: interface sounds, everyday foley, ambience beds, game and 8-bit chip sounds, drums, film and motion effects, and three short music loops.
  - **309 designs are learned from 692 public-domain recordings.** The repo holds no audio files; every sound is rendered by code on request, as a new take each time.
  - Realistic sounds are learned from recordings because the author judged formula-invented footsteps, punches and doors not good enough.
- **Asking.** Name the thing or job first ("coin pickup", "a light switch"), then the adjustments:
  - adjectives on eight axes (bright, hard, ring, size, space, width, energy, motion);
  - negation ("not harsh");
  - a surface ("rain on a tarp");
  - counts and timings ("three knocks", "400 ms");
  - material ("8-bit", "wooden").

  Ask again with "softer" or "drier" rather than browsing.
- **Output.** Every answer reports the design chosen, its length, peak time and loudness (LUFS). A built-in check catches clicks, cut tails and clipping, and three alternatives are offered. If the catalogue lacks the thing, earshot **says so plainly** and suggests a build.
- **Sets** give an app, a game or a film its sounds in one call. Speed: a one-shot takes a few seconds.

## Building what's missing (`earshot build`)

The agent names the parts in words. earshot finds a recording for each and lays them out as a small JSON recipe: scattered, repeated, pitch-bent, passing by or pulsing. Its listening model then scores the fit and says what is still off. A cookbook of 99 recipes ships with it.

It works for textures of many similar events and for pulsing (a swarm, a campfire, a purr). It does not work for rain on a new surface, a passing vehicle, voices or pure tones. Applause stays "a sketch".

## Listening (optional extra)

The extra installs two open models, CLAP and an AudioSet tagger: about 1.1 GB to download, cached locally and pinned, after which they run offline. Then earshot can:

- describe a file;
- rank files against a description;
- find the best moment in a long recording;
- tell recorded audio from synthesized;
- give a second-by-second account of a film soundtrack.

Film tools include a bank of 252 effects stored as code, kits, and `forge`/`fit`, which turn a sound into synthesis code.

## Using it from an agent

- **Install the skills** with `npx skills add Leonxlnx/earshot`.
- **Install the tool** with `pip install "earshot @ git+https://github.com/Leonxlnx/earshot"`. Install from GitHub: the `earshot` name on PyPI belongs to another project.
- **Interfaces:** a CLI, a Python package, an MCP server with 20 tools, and a Claude Code plugin with two commands. Python 3.10+; ffmpeg only for ogg, mp3 and video.
- **Size:** the base install (numpy, scipy, numba) is about 350 MB and downloads no model.

## How good it is (by its own validation)

- **Request understanding.** On development sets the first pick is right 91.8 to 96.8 % of the time. On 220 held-out requests written by an outsider, it was right only 69.1 %, or 76.4 % within the top three. **Naming the sound works far better than describing a mood.**
- **Listening.** 93 % of the sound effects in a 60 s film mix are found.
- **Quality judgement is human, not model.** The maintainer judged by ear, on pages that were not blind. Learned takes matched their recordings, but many of the newest sounds were measured and not yet judged by anyone.

## Licence

- **The code is MIT.**
- **Everything earshot renders is yours for any use, commercial included, with no credit needed.** The learned sounds come from CC0 or public-domain sources: BigSoundBank, Kenney, VCSL, VSCO-2 CE, Karoryfer and CC0 Freesound uploads.
- The listening models keep their own licences: CLAP Apache-2.0, AST BSD-3-Clause.

## Related

- **[Ten popular game skills](../ai-game-creation/ten-popular-game-skills.md)** and **[awesome gamedev agent skills](../ai-game-creation/awesome-gamedev-agent-skills.md)**: earshot fills the sound-effects gap for agent-built games and UIs.
- **[cctv-voice-mastering](cctv-voice-mastering.md)** masters narration. earshot makes the effects underneath it.
- **[CineCode](../ai-video-creation/cinecode.md)**: an agent film pipeline where generated SFX fit.

## See Also

- [cctv-voice-mastering](cctv-voice-mastering.md)
- [Five AI voiceover models](five-ai-voiceover-models.md)
- [Ten popular game skills](../ai-game-creation/ten-popular-game-skills.md)
- [Awesome gamedev agent skills](../ai-game-creation/awesome-gamedev-agent-skills.md)
- [CineCode](../ai-video-creation/cinecode.md)
- [Testing AI agents: 15 eval techniques](../ai-coding-agents/agent-eval-techniques.md): judge calibration and agent-as-a-judge
- [ZONOS3-Small](zonos3-small.md): Apache-2.0 61B-MoE (3.9B active) for expressive TTS, tagged ASR and audio understanding
