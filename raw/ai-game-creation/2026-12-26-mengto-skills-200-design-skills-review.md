# 一个设计师，把他的 200 多个 AI 技能全开源了：MengTo/Skills 里都有啥 (What's inside MengTo/Skills)

> Source: https://mp.weixin.qq.com/s/lfJ_Cg3KfExtPFXJRW5-yA
> Collected: 2027-01-01
> Published: 2026-12-26 (WeChat account AI源来如此)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping numbers and names. GitHub metadata collected 2027-01-01: MengTo/Skills 14942 stars, MIT, last push 2026-12-21; the clone had 310 SKILL.md files.

## Facts the wiki cites

- The README's opening instruction: give a linked SKILL.md to Codex, Claude Code or Cursor with the page or scene you want to build.
- The repo uses the Agent Skills format: a folder with SKILL.md (YAML header with name and description, then when to use, what to do first, defaults and pitfalls), optionally REFERENCES.md, ARTICLE.md and a runnable demo/ folder. Cursor supports it natively from version 2.4.
- Category counts in the README at the time: Web design 117, 3D rendering 51, game development 46, Codex workflows 20, illustration 14, video editing 12, UI 9, game combat 7 — over 200 skills.
- video-to-superprompt: give it a screen recording or animation video; it extracts frames with ffprobe/ffmpeg, analyses story, layout, motion, visuals and technical implementation layer by layer, and outputs a detailed reusable super prompt that a model can rebuild as HTML.
- Companion workflows: html-to-interaction-prompts (reverse an existing HTML page into reusable prompts for sections, hovers, animations and WebGL effects); stitched-full-page-capture (stitch a lazy-loading long page into one image so the AI sees the whole rhythm); daily-ui-inspiration (chain skills into a loop that browses, captures good landing pages and packs them as prompt sets).
- Demo-linked skills named in the article: paint-ink-on-scroll, relight-windblown-portraits, create-photo-grid-ripples.
- Cloud Pass: an homage to a viral 7-second AI motorbike clip, rebuilt as an interactive browser 3D world with Three.js; day, sunrise, sunset, rain and night skies. Three underlying skills: endless ride (a few road segments loop like a treadmill; distant castles and hills orbit slightly every 140 seconds, near fast and far slow); scroll fisheye (a Hitchcock dolly zoom — move the camera closer while widening the angle so the rider stays the same size while the world bends); particles and clouds (an air corridor in front of the rider, 920 particles on desktop and 425 on mobile; clouds rendered low-res first then composited back by distance).
- A tester found that feeding the three rules to an AI reproduced the camera and motion skeleton in one go, but the picture looked like rough blocks: skills handle skeleton and camera, not skin and art; the painterly look needs AI-generated backdrops or detailed 3D models and relighting.
- Philosophy (README): prompts are assets (save, version and collect them); specs beat vibes (clear constraints, iterate one or two changes at a time); references beat paragraphs (screenshots convey type, spacing, colour and layout rhythm better than text); skills are operating procedures (when to use, what first, defaults, pitfalls).
- Install: `npx skills add MengTo/Skills --skill '*' --agent claude-code --agent cursor`, or clone and place skills in .claude/skills/<name>/ (project) or ~/.claude/skills/<name>/ (personal). Count what you got with `find agent-skills -name SKILL.md | sort`.
- Cautions: the count drifts (75 at launch, 78, 176, now 200+) because it commits directly with no tags or lockfile — pin the commit SHA after installing. Claude Code-specific fields such as context: fork and allowed-tools are silently ignored by Cursor and Codex, so an isolation-dependent workflow may quietly change behaviour; verify in the target agent. Skills give the skeleton, not the art. Demos are a designer's working effects; review performance and edge cases before production.
