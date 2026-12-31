# lemo-animi: one-line stop-motion shorts without a video model

> Sources: lemomo-ai/lemo-animi README and LICENSE, collected 2026-12-21; 极客之家 (WeChat), 一句话拍出动画片，这个 Codex 插件直接封神, 2026-12-21
> Raw: [lemo-animi-readme](../../raw/ai-video-creation/lemo-animi-readme.md); [2026-12-21-lemo-animi-one-line-stop-motion](../../raw/ai-video-creation/2026-12-21-lemo-animi-one-line-stop-motion.md)
> Updated: 2026-12-31

## Overview

lemo-animi is a Codex plugin by Lemomo (LemoLab) that also works in Claude Code. From one sentence it makes a complete stop-motion short, such as a 40-second clay film about a penguin learning to flip pancakes. It writes the story and shot list, draws the puppets and sets, animates them frame by frame in code, scores and foleys the film, then opens a review page for your notes.

The key choice is in the README: **"Nothing is drawn by a video model."** An image model draws sheets of poses, and code cuts them up and moves them on twos. That gives the stepped, slightly halting motion of real stop-motion. It also costs far fewer tokens than per-second video models (per article). The project is about a month old with a few hundred stars (per article).

## Eight materials, each a fixed style package

The materials are clay, papercraft, tin, felt, cardboard, wooden puppet, crochet and patchwork. Each style folder fixes the prompt templates, lighting, camera grammar, score and foley, so you only name the material. Each has an official sample film made from one sentence, such as the clay film *Bobo's Pancake* (a pancake-flipping penguin) and the puppet film *Under the Lamp*.

## Pipeline

1. **Ask everything once.** It asks about style, story, length, size, narration and title cards in one panel, with defaults first, then runs to the end without stopping. It never suggests a story for you.
2. **Plan.** A story skeleton with seconds per part (setup, three tries, a low point, the turn), beats, a shot list and an image list.
3. **Draw.** Character sheets, empty backgrounds, 8-cell action sheets and 2×2 close-up sheets, all on transparent backgrounds.
4. **Animate in code.** Cells timed on twos or threes, camera moves, contact shadows, lighting and grade.
5. **Sound.** An original score from real instrument samples, foley on every contact, and optional English or Chinese narration and subtitles.
6. **Review.** A local page where you pause on a frame (Space, ←/→ to step one frame), press Enter and write a note. The note is pinned to the time, frame and shot. The agent answers each note and renders a new version until you click Approve.
   - In the article, a reviewer noted the felt hedgehog's feet "float". The agent pinned the feet and held each landing for 2 frames.
   - It waits up to half an hour. Notes are saved locally, so you can come back later.

| Length | Shots | Generated images |
|---|---|---|
| 20 s | 2–4 | ~10–14 |
| 40 s (default) | 5–8 | ~20–26 |
| 60 s | 6–12 | ~30–38 |
| 2 min | 12–22 | ~55–68 |

**Output:** an MP4 at 1920×1080 by default (portrait and square also available) and 24 fps. It comes with `production-log.md` (the plan and a self-review), a contact sheet, and an `.srt` file when narrated.

## Running it

- **Platform:** macOS or Linux only, not Windows. You need ffmpeg and Python 3.11–3.13 (or uv).
- **Install in Codex:** `codex plugin marketplace add lemomo-ai/lemo-animi`, then `codex plugin add lemo-animi@lemomo-ai`.
- **Install in Claude Code:** `/plugin install lemo-animi --marketplace lemomo-ai/lemo-animi`.
  - Run in auto permission mode, because a film runs a few hundred commands.
  - Claude can't draw, so pictures come from Codex on the same machine, or from an experimental adapter for your own image tool.
  - The styles were tuned only on Codex's image generation.
- **First film:** downloads about 1.7 GB (a Python environment plus instrument samples) into `~/lemo-animi-env`.
- **Model:** the README recommends GPT-6.2 Sol or Astra at High reasoning or above. The article's author used GPT-6.3 Astra.

## Author's tips (article)

- **Chinese idioms make ready-made scripts.** The author made three 40-second films and changed each ending on purpose:
  - 画龙点睛 in papercraft: the dragon sneaks off the wall to dot its own eyes;
  - 精卫填海 in crochet: the bird paves a shell path home for lost fish;
  - 愚公移山 in puppet: the mountain gets itchy and walks away.
- **Match the story to the material.** Clumsy puppets suit comedy; felt and crochet suit warm stories.

## Licence and privacy

- **CC BY-NC 4.0, plus extra terms.**
  - Non-commercial use is free with the credit "lemo-animi by Lemomo (LemoLab)".
  - Commercial use **of the tool or of films made with it** needs a commercial licence. That covers ads, client work, monetised channels and products.
  - Exception: an individual creator whose creator income over the last 12 months is no more than CNY 50,000 (USD 7,000) may monetise films on their own accounts, with credit. Client work is excluded.
- **Narration goes to Microsoft.** It uses Microsoft Edge's online voices, so the narration text is sent to Microsoft's speech service. Skip narration to keep it local.

## See Also

- [cinecode](cinecode.md): films written as one HTML file, also without a video model
- [Story to Hand-drawn Video](story-to-handdrawn-video.md)
- [huashu-art-motion](huashu-art-motion.md)
- [Papercraft](../ai-3d-and-motion/papercraft.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [Seven agent skills for explainer and motion video](seven-video-ai-skills.md): huashu, anatomy, sweety-handdraw, lemo-wake, simon-skills, vox-director, hand-drawn prompts
- [Five free tools that save video-model credits](five-free-tools-without-video-models.md): claymation (clay stop-motion in code), china (open viral-film workflow), EasyGame (18-platform mini-game publishing), cpp-motion-guide, LocAvatar
