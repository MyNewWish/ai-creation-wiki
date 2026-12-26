# Five open-source digital humans (数字人): AIRI, Open-LLM-VTuber, Fay, LiveTalking, Duix-Mobile

> Sources: 内向的河马 (WeChat), "GitHub 上最火的 5 个开源数字人项目：从 AI 虚拟生命到实时真人数字人", 2026-11-07; GitHub repository metadata, collected 2026-12-22
> Raw: [2026-11-07-five-open-source-digital-human-projects](../../raw/ai-video-creation/2026-11-07-five-open-source-digital-human-projects.md)
> Updated: 2026-12-26

## Overview

A roundup of five open-source "digital human" (数字人) projects. They range from anime-style AI companions to photoreal talking heads for live streams and phones. They solve different layers of the problem, so the useful question is which layer you need:

- **Companion or character:** AIRI, Open-LLM-VTuber.
- **Business agent with a face:** Fay.
- **Real-person video driving and streaming:** LiveTalking.
- **On-device SDK:** Duix-Mobile.

The article describes each project but gives no benchmarks. The stars and licences below are from GitHub at collection, not from the article.

## Side by side

| Project | What it is | Avatar | Notable | Stars | Licence |
|---|---|---|---|---|---|
| [AIRI](https://github.com/moeru-ai/airi) | AI "virtual life" companion | Live2D or VRM | real-time voice; Windows, macOS, Web; can play Minecraft and Factorio; any model | 52531 | MIT |
| [Open-LLM-VTuber](https://github.com/Open-LLM-VTuber/Open-LLM-VTuber) | AI VTuber or desktop voice assistant | Live2D | hands-free voice, **voice interruption**, runs locally, any LLM | 15389 | custom (GitHub: unclassified) |
| [Fay](https://github.com/xszyou/Fay) | digital-human **agent framework** linked to business systems | 2.5D, 3D, PC, web, mobile | knowledge base, tool calls, **MCP tool management**, wake word and interruption | 13685 | GPL-3.0 |
| [LiveTalking](https://github.com/lipku/LiveTalking) | real-time **talking-head engine** | real-person image | Wav2Lip, ER-NeRF or MuseTalk lip sync; WebRTC and RTMP output | 12122 | Apache-2.0 |
| [Duix-Mobile](https://github.com/duixcom/Duix-Mobile) | **on-device** digital-human SDK | real-person | Android, iOS, tablets, in-car; lip sync; your own LLM, ASR and TTS; free sample avatars | 8390 | Duix Community License |

## Notes per project

- **AIRI.** The most-starred of the five, and pushed daily at collection. It aims beyond chat: the character gets a look, a voice, and the ability to act in digital worlds such as games. It is the closest of the five to a self-hosted AI companion.
- **Open-LLM-VTuber.** It is a voice loop: speech recognition, then the LLM, then speech synthesis, with a Live2D avatar. **Barge-in** is the standout: you can interrupt it mid-sentence. Its last push at collection was 2026-05-15, so it is less active than the others.
- **Fay.** This one treats the avatar as a front end for a business agent, for example a customer-service avatar that looks things up in a knowledge base and calls tools. Note that GPL-3.0 has copyleft obligations if you ship it.
- **LiveTalking.** It does only the face. You supply text or audio, it lip-syncs an avatar image, and it streams the result over WebRTC or RTMP. For a conversational avatar you still add an LLM and voice modules. Typical uses are virtual livestreams, customer service and online teaching.
- **Duix-Mobile.** It runs the avatar on the device instead of in the cloud. Its repo claims under 1.5 s latency. **Read the Duix Community License before commercial use**; the article flags that it is not MIT or Apache.

## How these relate to other wiki pages

- **[LocAvatar](locavatar.md)** is a local GPU real-time avatar built on a Vidu S3 Avatar port. It sits in the same layer as LiveTalking, but with a single model and a full voice pipeline.
- **[Vidu S3](vidu-s3.md)** is the hosted model LocAvatar ports.
- **[GNM](../ai-3d-and-motion/gnm.md)** is Google's 3D head model, a research building block for 3D digital humans rather than an app.
- For the voice layer these projects plug in, see [five AI voiceover models](../speech-and-voice/five-ai-voiceover-models.md) and [Voicebox](../speech-and-voice/voicebox.md).

## See Also

- [LocAvatar](locavatar.md)
- [Vidu S3](vidu-s3.md)
- [GNM](../ai-3d-and-motion/gnm.md)
- [Voicebox](../speech-and-voice/voicebox.md)
- [Five AI voiceover models](../speech-and-voice/five-ai-voiceover-models.md)
- [LangCore Live2D Studio](../ai-3d-and-motion/langcore-live2d-studio.md): build a face-tracked Live2D-style avatar from one character sheet
- [Humanoit](../ai-3d-and-motion/humanoit.md): browser editor for building a rigged 3D character to drive
- [ZONOS3-Small](../speech-and-voice/zonos3-small.md): Apache-2.0 61B-MoE (3.9B active) for expressive TTS, tagged ASR and audio understanding
- [Mesh Avatar Studio](../ai-3d-and-motion/mesh-avatar-studio.md): one illustration → agent-rigged 2D mesh avatar you stream as through OBS
- [talkinghead](talkinghead.md): one photo + speech → lip-synced talking video; 169 MB Ditto student, real time on a 4 GB laptop GPU
- [Loxi-Edit](loxi-edit.md): real-time live-stream character replacement from one reference image (Apache-2.0, 41 FPS on 4 GPUs, ~0.4 s latency)
- [PersonaLive](personalive.md): streaming portrait animation from a webcam (Apache-2.0); choppy on a 3090 in one hands-on test
