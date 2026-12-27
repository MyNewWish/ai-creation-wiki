# 实测 3000 星开源代码视频工具：AI 自媒体场景下的能力边界与实操建议 (Hands-on with explainer-video)

> Source: https://mp.weixin.qq.com/s/qCbWkZu1Vtn8vPesEAhCKQ
> Collected: 2026-12-27
> Published: 2026-12-18 (WeChat account 猫大人AI日记; image post with caption)

> **Note:** The post is the author's copyright and is not reproduced. This excerpt paraphrases the caption and the image captions in English, keeping names and numbers. Images were not stored. The title's "3000 星" is the star count at the time.

## Facts the wiki cites

- Tested doorlessai/explainer-video locally: a 24-second 3D scene rendered in under a minute; text and numbers stay sharp, without the garbling and drift of AI-generated video.
- Image captions: fern-3d-crime-room — 1,204 lines of Three.js code, a 24-second film rendered in 53.14 秒; kurzgesagt-cosmos — 983 lines of Canvas vector paths, rendered live in pure code; the 16:9 render was 45.56 秒 / 3.8 MB / -14.1 LUFS; the 9:16 render passed QA all green but the 3D was cropped.
- One source gives landscape and portrait in one go; changing a word and re-rendering takes under a minute, saving API fees.
- Pitfalls: long Chinese sentences don't wrap automatically and need manual line breaks; the default voice is weak, so connect your own TTS; in portrait the 3D model gets cropped and the automatic QA doesn't catch it.
- Advice: don't use it to replace models like Kling; atmospheric B-roll narrative still needs AI video. For data charts and code demos it is excellent as inserts. Wrap two or three templates into a fixed component library and swap copy and numbers each episode.
