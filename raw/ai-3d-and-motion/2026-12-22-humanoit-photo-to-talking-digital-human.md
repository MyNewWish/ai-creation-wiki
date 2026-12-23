# 从一张图到溪边娇羞美少女：开源 Humanoit 让 3D 数字人…全流程进浏览器，还能直接实时对话 (From one image to a talking digital human with Humanoit)

> Source: https://mp.weixin.qq.com/s/wuWWEe26F-BpvVgBp0hB1g
> Collected: 2026-12-23
> Published: 2026-12-22 (WeChat account AI for Frontend)

> **Note:** The full article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. Version and cost claims are the article's; they were not checked against the repo.

## Facts the wiki cites

- Within days of open-sourcing, Humanoit reached the five-to-six-thousand-star range; developer Avetis Zakharyan built it with Three.js.
- Version 1.1: the feet gained full anatomy (muscles, fat, tendons); hands have matching fine structure. Underlying anatomy is key to baking skin deformation correctly and to close-up animation.
- Version 1.2: added LLM Skills and an automated workflow wizard; with MCP, AI agents can operate the editor. The wizard targets the problem that matching a photo leaves the face, hair and clothes slightly off. After 1.2 the editor starts faster and no longer needs a large download up front.
- The skills cover face, hair, clothing, hands and feet, fitting and the wizard, so Claude, Codex or GPT-style agents operate the editor step by step instead of guessing parameters.
- A high-fidelity flow can call external services such as Gemini and Tripo3D; a complete character takes about one to two hours at a cost on the order of 1 US dollar; a free basic flow can be run first.
- Advanced features such as cloth simulation use the local Companion program. Opens in desktop Chrome or Edge.
- Suggested stages: shape → facial features → hair → clothing → materials → compare and correct → export check (face count, bones, animation compatibility).
- The author's case: analyse a reference photo (face shape, proportions, hairstyle and colour, body, clothing); shape body and face; groom hair; detail hands and feet; design clothing from 2D patterns with cloth drape and auto-refit after body changes; rig, pose and animate (sitting by a stream, foot kicking the water, hands crossed, shy); export a rigged, animated GLB into the team's existing real-time digital-human dialogue system (lip-sync, expression driving, voice). For motion, they first generated an action video with Seedance 2.5 and handed it to GPT.
- The article says Humanoit is not a replacement for all professional software, but compresses body, hair, clothing and animation workflows into one browser tab and lets AI take part.
