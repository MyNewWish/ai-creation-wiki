# 谷歌小绿人开源 3 天被玩明白了：一段舞蹈视频，动作搬进你的 3D 角色 (Three days after Google open-sourced its "little green man", people have figured it out: a dance video's motion moved into your 3D character)

> Source: https://mp.weixin.qq.com/s/h2YelhOnywtSCwLDG6VYyw
> Collected: 2026-12-25
> Published: 2026-12-25 (WeChat account AiBot机器人对话)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. The demos are a third party's posts, described by the article; not verified here.

## Facts the wiki cites

- Japanese developer studio_yebisu posted demos: a real person's expressions drive GNM's green parametric model in real time, and an anime character copies them in sync, keeping details such as bared teeth and head tilts. A second demo shows the green model and an anime character dancing together, full-body motion transfer with GNM Body.
- The article's repo check: google/GNM, 9,268 stars, updated 12月21日, Apache 2.0 with commercial use allowed.
- GNM Head: eyeballs, teeth and tongue have separate parameters; adjustable skin material. GNM Body (preview, released 12月21日): body, head and hands modelled together, skeleton and soft-tissue identity decoupled. GNM Prediction: monocular suite that tracks 729 facial and mouth keypoints from ordinary video and outputs 68 OpenXR expression weights.
- Framing: traditional mocap needs suits, optical markers and multiple cameras costing tens to hundreds of thousands; GNM's route replaces that with a video, leaving compute and some engineering. Useful for VTubers, indie animation and AI game NPCs.
- Getting started: have Claude Code or Codex study the repo and run the official Prediction example first; community bridges exist: a ComfyUI plugin (ComfyUI-MFM) and a Houdini asset (gnm-houdini).
- Cautions: Body is a preview, so don't expect Head-level precision and stability from full-body transfer; when learning motion from someone else's dance video, respect the original creator's copyright and clear rights before commercial use.
