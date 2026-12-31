# Seven agent skills for explainer and motion video (huashu, anatomy, sweety-handdraw, lemo-wake, simon-skills, vox-director, hand-drawn prompts)

> Sources: 唐小仙的Ai笔记 (WeChat), "7 个专门做视频的AI-Skill，覆盖艺术动画，原理科普，手绘视频，商业品牌内容。", 2026-11-18; GitHub repository metadata, collected 2026-12-22
> Raw: [2026-11-18-seven-video-ai-skills](../../raw/ai-video-creation/2026-11-18-seven-video-ai-skills.md)
> Updated: 2026-12-31

## Overview

A roundup of seven agent skills for creators who make explainers, knowledge voiceovers and brand motion, but get stuck on the visuals. Each skill owns one **look**. Pick by the kind of video, not by feature count. Most draw with code rather than calling a video model, so a style is repeatable across a series.

The descriptions come from the article. The stars, licences and creation dates are from GitHub at collection, and **anatomy's GitHub description differs from the article's** (see below).

## Side by side

| Skill | Look | Input → output | Best for | Stars | Licence |
|---|---|---|---|---|---|
| [huashu-art-motion](huashu-art-motion.md) | 35 art styles | idea → code-driven art animation, style reusable across models | art shorts, mood openers, a consistent series | 8989 | MIT |
| [anatomy](https://github.com/wheresryan22/anatomy) | isometric machine cutaways | machine or system → interactive isometric SVG (optional WebGL) | STEM and industrial explainers (engines, rockets, power plants) | 32555 | MIT |
| [sweety-handdraw-video](https://github.com/threerocks/sweety-handdraw-video) | 20 hand-drawn styles | voiceover copy or article → full hand-drawn explainer, drawn by code, no video API | lessons, knowledge explainers, story narration | 1408 | MIT |
| [lemo-wake](https://github.com/lemomo-ai/lemo-wake) | 3D-feeling loop | one still → about 5 s seamless loop (MP4, GIF, WebP, Live Photo) | animated logos, covers, stickers | 474 | unclassified by GitHub |
| [simon-skills](https://github.com/trustfuture/simon-skills) | whiteboard explainer | topic → web research, script, voiceover, visuals, cover, publishing copy | faceless long-form explainer series | 604 | MIT |
| [vox-director](https://github.com/Alisa0808/vox-director) | Vox-style paper collage | topic → finished collage explainer or ad (Atlas Cloud + ffmpeg) | essays, book and film reviews, opinion pieces | 3712 | MIT |
| [hand-drawn-video-prompts](https://github.com/kaomei/hand-drawn-video-prompts) | soft crayon chibi | Chinese script → 9:16 storyboards plus image and animation prompts (for Flow and Nano Banana) | parenting, early education, light knowledge shorts | 380 | MIT |

## Notes

- **The article's picks:**
  - for hard mechanism animation, anatomy;
  - for hand-drawn voiceover, sweety-handdraw-video first;
  - for everything in one pass, simon-skills.
- **anatomy is the outlier** in reach: 32555 stars, the most here by far. The article sells it as step-by-step teardown *animation*. Its GitHub description says it makes detailed, interactive **isometric illustrations** as SVG, with optional WebGL and 3D effects. Expect illustration first, motion second. For a hands-on teaching use, see [Teaching with the anatomy skill](../interactive-learning/anatomy-interactive-teaching-aids.md).
- **Two kinds of skill.** Five render the video themselves: huashu, sweety-handdraw, lemo-wake, simon-skills and vox-director. hand-drawn-video-prompts only writes **prompts** for an external image or video model, and anatomy outputs an interactive illustration.
- **Dependencies differ.** sweety-handdraw-video voices with [VoiceStudio](../speech-and-voice/voicestudio.md), according to its GitHub description. vox-director runs on Atlas Cloud, a hosted service. lemo-wake's licence is not a standard one GitHub recognises, so check it before commercial use.
- **The article's own caveat:** none of these produce a flawless finished film. They remove repetitive visual work so the time goes into the script.

## Related wiki pages

- [huashu-art-motion](huashu-art-motion.md): its own page, with the 35 styles and 9 explainer grammars.
- [Story to Hand-drawn Video](story-to-handdrawn-video.md) is another hand-drawn diary-style skill (Remotion), a neighbour of sweety-handdraw-video.
- [lemo-animi](lemo-animi.md) is lemo-wake's sibling from the same Lemomo team, making one-line stop-motion shorts.
- [Shuohao skills](shuohao-skills.md) and [awesome short-drama skills](awesome-short-drama-skills.md) are other skill bundles for video.

## See Also

- [huashu-art-motion](huashu-art-motion.md)
- [Story to Hand-drawn Video](story-to-handdrawn-video.md)
- [lemo-animi](lemo-animi.md)
- [VoiceStudio](../speech-and-voice/voicestudio.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [cctv-voice-mastering](../speech-and-voice/cctv-voice-mastering.md): documentary-style mastering for explainer voiceovers
- [Cinetic](cinetic.md): MIT motion-design skill/plugin; agent turns a brief into a launch film with music, plus the editable code
- [Teaching with the anatomy skill](../interactive-learning/anatomy-interactive-teaching-aids.md): interactive teaching aids built with anatomy, and why the expert still has to check them
- [What drives views on AI cartoon Shorts](../content-tools/ai-cartoon-shorts-views-study.md): once you can make the Shorts, what moves views
- [explainer-video](explainer-video.md): 133 YouTube-explainer styles rendered in pure Three.js/Canvas code, 16:9 and 9:16
- [darwin-skill](../ai-coding-agents/darwin-skill.md): evolve agent skills by blind-comparing real outputs with held-out tests; keep or roll back
- [AI Motion Studio](ai-motion-studio.md): routing rules, 6 skills and a profile installer over 38 open-source video, 3D and audio tools for coding agents
