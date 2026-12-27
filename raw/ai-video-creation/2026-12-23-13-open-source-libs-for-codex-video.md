# 13个开源库喂给Codex，视频才满血 (13 open-source libraries to feed Codex for video)

> Source: https://mp.weixin.qq.com/s/WKKDPVtkFc3q8f-39aatLA
> Collected: 2026-12-27
> Published: 2026-12-23 (WeChat account AI赛博搬砖工; image post with caption; the post says parts were AI-assisted)

> **Note:** The post is the author's copyright and is not reproduced. This excerpt paraphrases the caption in English, keeping names and numbers. Images were not stored. Licence statements are the post's and were not checked here.

## Facts the wiki cites

- Thesis: let the model (GPT-6.3 Astra in the post) be the dispatcher that writes code, calls tools and chains steps; 13 open-source libraries do images, camera, editing and sound. Feed their repositories to Codex and call them by stage.
- Code to video: HyperFrames (HTML, CSS and animation to MP4, supports Codex); Manim (explainer and science animation); MoviePy (Python cutting, joining, titles).
- 3D and VFX: ComfyUI (local node workflows for images and video); Three.js (web 3D scenes and camera moves); Blender MCP (AI drives Blender modelling and scenes); Wan2.2 (Alibaba Tongyi Wanxiang open video model, text-to-video and image-to-video).
- Editing: OpenCut (open-source editor); FFmpeg (audio, video, subtitles); LosslessCut (fast lossless trimming).
- Voice and music: Fish Speech (TTS and voice cloning); Chatterbox (emotion-controllable voice; the post says the repository stopped maintenance from 2026 年 8 月, kept as an MIT archive); AudioCraft (MusicGen for music, AudioGen for sound effects).
- Licence warnings: Fish Speech uses the Fish Audio community licence, free for commercial use under 50 万美元 annual revenue (hosted services excluded; S2-Pro weights under a research licence), otherwise a separate licence is needed; AudioCraft code is MIT but model weights are CC-BY-NC 4.0, non-commercial only.
- First step: pick the weakest stage of your video, choose 1 to 2 libraries from that category, have Codex install them and render a sample of about 5 seconds, then decide whether to add the next.
