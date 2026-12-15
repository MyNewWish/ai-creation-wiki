# LocAvatar 是一个完全开源的实时 AI 数字人项目（社交媒体帖子）

> Source: Text pasted by the user into the conversation (social-media post; original URL and author not given)
> Collected: 2026-12-12
> Published: Unknown

LocAvatar 是一个完全开源的实时 AI 数字人项目，核心是原生 C++20/CUDA，不是 Python 套壳。

整套语音到视频栈全部在本地单卡运行：Silero VAD + SenseVoice-Small-INT8 ASR + MOSS-TTS-Nano-100M + Vidu S3 Avatar Mini INT4 + NanoVSR 超分，不依赖云 GPU。

性能：RTX 5090 在 768×1280 下 40.66 fps（1.69× 实时）；RTX 4090 在 576×960 下 24.39 fps；4× RTX 2080 Ti --pipeline 16.17 fps；单张 2080 Ti 也能离线生成 384×640→768×1280。

功能：任意肖像、任意宽高比、32 像素自动对齐；1–15 秒语音克隆；多 OpenAI 兼容 LLM 对话；实时打断与协作取消；换声不重启引擎。

平台：Linux NVIDIA CUDA（sm_75/89/120）已支持 CLI、Web Demo、多 GPU；Windows / macOS 即将到来。

模型下载：
hf download locraftapp/vidu-s3-avatar-mini-int4 --local-dir models/avatar-mini-int4

#LocAvatar #数字人 #开源 #CUDA #AI数字人 #实时渲染
