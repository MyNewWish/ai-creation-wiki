# 神级 Skill Papermorph 开源，把一本书变成会讲课、能答题的动画网页、视频

> Source: https://mp.weixin.qq.com/s/jyWsQ53yu3AsTvMPShSyFw (WeChat article, author mojianpo; text pasted by the user because the page was behind a captcha)
> Collected: 2026-12-15
> Published: 2026-11-19

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English, plus a few short quotes. Read the original at the source link above. The article states its figures were measured on 2026-11-19 (本文撰写当日).

## Claims

- Papermorph: open-source skill for Claude Code and OpenCode that turns a book (textbook PDF, story, etc.) into animated, narrated, interactive static web pages; the AI splits chapters, writes narration, storyboards, aligns a timeline and writes exercises. Papermorph itself "不做任何东西": it is a production process / "做书说明书" written for the AI.
- Repo github.com/DozenTwelve/Papermorph: MIT, 1793 stars / 233 forks, created 2026-10-03, last commit 2026-11-16. Online bookshelf: papermorph.diamonddoge.org.
- Author ran it locally: a birch-coloured bookshelf with 20-odd books; Elementary Algebra chapter 61 narrates quadratics, the parabola animates, formula letters light up; after each segment it pauses for a question, answers are graded on Enter, wrong answers show a worked solution. Each lesson shows an estimated duration; contents, covers and progress saving.
- Planned three book types, four forms in practice:
  - Textbooks with in-lesson quizzes and chapter exercises. Official shelf: 初等代数 68 章, 线性代数 40 章, 初等数学 23 章, 初等物理 9 章. Linear algebra shows three equations as three draggable planes in 3D.
  - Picture books: a paper-puppet theatre with voice, subtitles, sound effects and camera moves; for pre-readers it pauses for a find-it game and does not say a wrong click is wrong. Millions of Cats: puppets cut from the 1928 original pages, hand lettering kept.
  - Documentaries and vertical shorts: a ten-minute film can be cut into a series of under-three-minute vertical shorts.
  - Playable pages: Orwell's Shooting an Elephant as an interactive page (aim the rifle, muzzle view, fire); an explorable map of Europe 1919 到 1929 with four philosophers.
- Narration is the master track: markers are embedded before words in the narration; a visual action fires when that word is spoken. TTS reads first, word times are measured, animations are scheduled onto them.
- Repo evidence (author's clone): `timings.js` in algebra chapter 61 defines per-beat `dur` (e.g. 32.928), `marks` (action trigger times, e.g. "std": 4.609) and `cues` (subtitle timestamps). Audio is cut per beat, e.g. drag.mp3, energy.mp3, incline.mp3 in the physics chapter.
- Self-checks before output: contact sheet, overlap check, empty-frame check, end-to-end tests, then a "导演级复盘" review against already-approved books. engine/ holds check_latex.py, check_i18n.py, check_volume.py.
- Large chapters go to a team of sub-agents; each step can use a different model (Opus, GPT, Sonnet used on the official shelf).
- Cost (per README): an illustrated physics chapter about 10 到 18 美元 of model usage; picture-book voice-over under 0.45 美元 per book in the latest batch.
- Output is all static web pages: no server, database or accounts; one book = one folder; progress stored in the reader's browser. Export 1080p MP4 with subtitles frame by frame; one command packages SCORM for an LMS. Each book carries its own copy of the player engine so engine upgrades don't break old books.
- Requirements: uv, ffmpeg, Playwright (plus Node.js). Voice defaults to free Edge TTS or local Kokoro; ElevenLabs voice, image-to-video and background painting are paid options needing API keys. FAQ: using someone else's textbook PDF is fine but verify copyright before publishing.
- Workflow: choices saved to style.json so every chapter keeps one style; `/papermorph` in Claude Code recognises the book and recommends a first chapter and animation level. Allow an afternoon per illustrated chapter.
- Shallow clone: 7753 个文件; `serve.py 8765 site` serves the local bookshelf, titled "Papermorph, the animated bookshelf".
- Community has run it in other agent products such as 豆包.
- The official guide itself warns big chapters tend to get numbers out of sync with narration and wrong exercise answers, hence the self-checks. The maintainers say they take commissions to build pipelines for a publisher's own books and style.

## Short quotes

- "旁白是主轴，画面是跟班。"
- "工具把制作成本打下来了，判断力反而更值钱了。"

## Install

```
npx skills add DozenTwelve/Papermorph --skill papermorph --agent claude-code
uv run --with playwright playwright install chromium firefox
git clone --depth 1 https://github.com/DozenTwelve/Papermorph.git
python3 .claude/skills/papermorph/scripts/serve.py 8765 site
```
