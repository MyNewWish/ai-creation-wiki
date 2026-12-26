# Teaching with the anatomy skill: AI-made interactive 3D teaching aids (coffee machine, laptop, Earth's orbit)

> Sources: findyi (WeChat), "一个开源Skill，让我看清了AI教育真正的机会", 2026-12-25; wheresryan22/anatomy repository metadata, collected 2026-12-26
> Raw: [2026-12-25-anatomy-skill-ai-education](../../raw/content-tools/2026-12-25-anatomy-skill-ai-education.md)
> Updated: 2026-12-26

## Overview

**anatomy** (wheresryan22/anatomy, MIT, 33185 stars at collection) is an agent skill that makes **detailed, interactive isometric illustrations of machines and systems**. A blogger used it in Codex and found its best use is **teaching**: models you can rotate, take apart and run experiments on, instead of fixed videos.

## Three builds

1. **Coffee machine teardown lesson.** Three modules: teardown, the water path and a grinding experiment, plus a downloadable handout.
   - **Pump stop:** drag the timeline to the pump stop at second 15. Pressure drops to zero in seconds, the cup stays at 18 grams, and the leftover water visibly reverses through a three-way valve into the drip tray.
   - **Grind size:** change only the grind. In 27 seconds, coarse gives 48 grams, medium 36 and fine 24; to reach 24 grams, coarse takes 15 seconds and fine 27.
2. **Laptop teardown.** A Framework Laptop 13, chosen because its structure is publicly documented, at true scale. It labels **121 screws**, shows the layers and numbers the screw order. A thermal toggle shows a slow fan running nearly 10℃ hotter.
3. **Classroom test: Earth's orbit and the subsolar point.** This is where it got hard. **The first versions had clear factual errors** that would mislead students, and had to be corrected step by step. The finished aid is a **single-variable experiment**: Harbin on the summer solstice, with one slider for axial tilt, showing how daylight length changes. It's delivered as **offline HTML**.

## The argument

- **Why not just use videos?** Videos are fixed scripts and can't change their conditions. Good animations exist only for popular topics, because each costs a team weeks and tens of thousands of yuan. Niche topics have nothing.
- **Custom teaching aids are now nearly free.** A teacher who knows the subject can build one around their own lesson in an evening or two. Learners can build one around their own sticking point.
- **The expert matters more, not less.** The AI doesn't know when wrong proportions or physics will mislead. **Subject expertise and checking are the bottleneck.**

## How to apply it

- **One variable at a time.** Build around a single changeable variable with a visible result, so learners guess, then test.
- **Check before teaching.** Review every number and proportion before it reaches students.
- **Ship offline HTML,** so it runs in any classroom.
- **Same idea, other formats.** The pattern carries over to explainer video. See [Seven agent skills for explainer and motion video](../ai-video-creation/seven-video-ai-skills.md), which notes that anatomy produces illustration first and motion second.

## See Also

- [Seven agent skills for explainer and motion video](../ai-video-creation/seven-video-ai-skills.md)
- [GPT-Ada game-dev lessons](../ai-game-creation/gpt-ada-game-dev-lessons.md)
