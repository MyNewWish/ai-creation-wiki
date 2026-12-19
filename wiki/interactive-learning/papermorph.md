# Papermorph (DozenTwelve)

> Sources: mojianpo (WeChat), "神级 Skill Papermorph 开源，把一本书变成会讲课、能答题的动画网页、视频", 2026-11-19
> Raw: [2026-11-19-papermorph-book-to-animated-lesson-pages-and-video](../../raw/interactive-learning/2026-11-19-papermorph-book-to-animated-lesson-pages-and-video.md)
> Updated: 2026-12-15

## Overview

Papermorph ([DozenTwelve/Papermorph](https://github.com/DozenTwelve/Papermorph), MIT) is an agent skill for Claude Code and OpenCode. It turns a book, such as a textbook PDF or a story, into a folder of static web pages that narrate, animate and quiz the reader, and can also export video. The skill makes nothing itself. It is a written production process, a "做书说明书" (book-making manual) for the AI. Following it, the agent splits the book into chapters, writes the narration, storyboards it, aligns a timeline, writes exercises and checks its own output. The human makes the key choices at each fork. At the time of the article (2026-11-19) the repo had 1793 stars and 233 forks; it was created on 2026-10-03, with the last commit on 2026-11-16. Everything here comes from one WeChat article. Its author cloned and ran the repo, and quotes cost figures from the README.

## What it makes

The official online bookshelf is papermorph.diamonddoge.org. The author lists four forms:

- **Textbooks.** Formulas, figures and scenes change in step with the narration. Each short segment ends in a quiz question that is graded on Enter, and a wrong answer shows a worked solution. Chapter exercises, estimated lesson times, covers and saved progress are included. The official shelf has 初等代数 68 章 (Elementary Algebra, 68 chapters), 线性代数 40 章 (Linear Algebra, 40), 初等数学 23 章 (Elementary Mathematics, 23) and 初等物理 9 章 (Elementary Physics, 9). In linear algebra, three equations appear as three draggable planes in 3D, so you can watch their intersection move.
- **Picture books.** A paper-puppet theatre in front of code-drawn sets, with voices, subtitles, sound effects and camera moves. For children who can't read yet, it pauses for a find-it game in which a wrong click is not called wrong. In *Millions of Cats*, the puppets are cut from the 1928 original's own pages, hand lettering and all.
- **Documentaries and vertical shorts.** Public-domain prints, old maps and charts animate under narration. A ten-minute film can be recut into a series of vertical shorts under three minutes each.
- **Playable pages.** Orwell's *Shooting an Elephant* becomes a page where you aim and fire the rifle, with a view down the barrel. An explorable map of Europe 1919 到 1929 follows four philosophers year by year.

## Narration drives the picture

Most courseware is animated first and voiced afterwards. Papermorph reverses this: "旁白是主轴，画面是跟班", meaning the narration is the main track and the picture follows it. Markers are placed before words in the narration script. TTS reads the script first, the time of each word is measured, and each visual action fires when its word is spoken.

In the author's clone, chapter 61 of the algebra book has a `timings.js`. For each beat it gives:
- a total `dur`, e.g. 32.928 seconds;
- `marks`, the times at which visual actions fire, e.g. `"std": 4.609`;
- `cues`, the timestamps of each subtitle line.

Audio is also cut per beat. The physics chapter has one file per topic, such as `drag.mp3`, `energy.mp3` and `incline.mp3`. The author calls this the design most worth copying, beyond courseware too: for live captions, interactive demos and podcast visualisation.

## Self-checking pipeline

- **Checks before output.** A contact sheet of key frames, an overlap check, an empty-frame check and end-to-end tests. Then a "导演级复盘" (director-level review) against books already approved, fixing whatever it finds. The repo's `engine/` has scripts such as `check_latex.py`, `check_i18n.py` and `check_volume.py`.
- **Sub-agent teams.** Large chapters go to a team of sub-agents, and each step can use a different model. The official shelf used Opus, GPT and Sonnet in turn.
- **Known failure modes.** The project's own guide warns that big chapters tend to drift: numbers fall out of sync with the narration, and exercise answers come out wrong. That is why there are so many checks.
- **Cost (README).** About 10 到 18 美元 (US$10–18) of model usage for an illustrated physics chapter. Picture-book voice-over cost under 0.45 美元 (US$0.45) per book in the latest batch.

## Output: one book, one folder

- **Static files only.** No server, database or accounts. A book is a folder that you can copy to a USB stick, put on static hosting or send as a file. Reading progress stays in the reader's browser.
- **Video and LMS.** Export frame by frame to 1080p MP4 with subtitles, or package for an LMS with one SCORM command.
- **Player bundled per book.** Each book carries its own copy of the player engine, so later engine upgrades can't break finished books.

## Install and use

- **Requirements.** Node.js, uv, ffmpeg and Playwright browsers.
- **Voice.** Free Edge TTS or local Kokoro by default. ElevenLabs voices, image-to-video and painted backgrounds are paid options that need API keys.
- **Install the skill:** `npx skills add DozenTwelve/Papermorph --skill papermorph --agent claude-code`. Then put the PDF in the working directory and run `/papermorph`. It identifies the book and recommends a first chapter and an animation level.
- **Consistent style.** Your choices are saved to `style.json`, so every chapter keeps the same style. Allow about an afternoon for an illustrated chapter.
- **Browse without an agent.** `git clone --depth 1` (7753 个文件, 7753 files), then `python3 .claude/skills/papermorph/scripts/serve.py 8765 site` serves the local bookshelf.
- **Copyright.** The README FAQ says you can build a book from someone else's textbook PDF, but should check copyright before publishing it.
- **Other agents.** People have run it in other agent products, such as 豆包 (Doubao).
- **Commissions.** The maintainers say they take commissions to build pipelines for a publisher's own books and style.

## Caveats

- **One source.** All facts come from one enthusiastic article. The README was not collected separately, and nobody independently checked the cost figures or the quality of the output.
- **Quality still needs a person.** In the author's words, "工具把制作成本打下来了，判断力反而更值钱了": the tool has cut production costs, so judgement is worth more than ever. The quality ceiling stays with someone who knows the subject and reviews the result frame by frame.

## See Also

- [Interactive 3D textbooks and learning sites](interactive-3d-textbooks.md): hand-built interactive textbooks (Livebook, Every Joule), and that article's cautions on AI-made teaching pages
- [Story to Hand-drawn Video](../ai-video-creation/story-to-handdrawn-video.md): another skill turning stories into narrated animation
- [huashu-art-motion](../ai-video-creation/huashu-art-motion.md): agent skill for explainer animation in code
- [AI video creation tools compared](../ai-video-creation/ai-video-creation-tools-compared.md)
- [Papercraft](../ai-3d-and-motion/papercraft.md), a skill for pop-up paper scenes, pages and films
- [电学实验沙盒](electricity-lab-sandbox.md)
