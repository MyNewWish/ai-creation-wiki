# VibeVoice (Microsoft)

> Sources: 晚风逐云开 (WeChat), "微软开源 VibeVoice：10 秒克隆声音、一次生成 90 分钟对话，本地部署免费用", 2026-11-24
> Raw: [2026-11-24-microsoft-vibevoice-open-source-voice-cloning-90-minute](../../raw/speech-and-voice/2026-11-24-microsoft-vibevoice-open-source-voice-cloning-90-minute.md)
> Updated: 2026-12-22

## Overview

VibeVoice (microsoft/VibeVoice) is Microsoft's open speech model for voice cloning, long-form multi-speaker speech and streaming output. According to the source article:
- Microsoft pulled it soon after release over deepfake worries, because it was "too realistic".
- It is back as open source under MIT, free for commercial use, now with watermarked output and terms of use that restrict misuse.
- The repo has 5.5 万 GitHub stars (5.5 × 10,000).

Everything here comes from one Chinese self-media article, not from the README or paper. The article names no model sizes, benchmarks or release dates, and it put the repo link and deploy commands in its comment section, which was not collected. Treat its figures as the article's claims.

## Claimed capabilities

- **Voice cloning from 10 seconds of audio.** The clone keeps tone, pauses and breathing. Samples of 30 seconds or more raise similarity further.
- **Multi-speaker dialogue in one pass.** A four-person script gets a voice per role, with speakers taking turns naturally. The article pitches this for podcasts, radio drama and course dialogues.
- **Long-form output.** It produces up to 90 minutes of continuous speech in a single run, with a stable voice throughout.
- **Streaming.** About 200 ms to the first audio chunk, which makes real-time conversation possible.
- **Speech recognition.** The article mentions transcription in 50-plus languages, and pairs it with dubbing in a transcribe → translate → re-voice workflow.
- The article rates its Chinese multi-speaker dialogue as top tier among open models. That is the author's opinion, and the article itself tells readers not to trust demo samples.

## How it works (article's two-sentence version)

- **Long-form stability.** Ordinary models drift over long generations because context scatters sentence by sentence. VibeVoice keeps compressing the overall style of the speech so far at a very low bit rate, a kind of running "voice outline". As a result the voice at minute 80 still matches minute 1.
- **Low latency.** It comes from a streaming architecture that emits sound while it computes.

## Running it locally

- **Platforms and hardware:** Windows and Linux. 8GB of VRAM runs the small version; the full long-form version needs 16GB or more.
- **Commands:** the article gives `git clone https://github.com/microsoft/VibeVoice.git`, `pip install -r requirements.txt`, then `python demo.py --model <size>`. These read as generic and are unverified against the repo.
- **Easier routes:** community Web UIs and one-click bundles are said to exist.
- **Tips the article gives:**
  - Short of VRAM: start with the small model, then try community quantized or CPU builds, or free cloud GPU credits.
  - Recording a cloning sample: a quiet room, the phone about a fist's width from your mouth, 30 seconds at a calm, normal pace. Quality matters more than length, and heavily compressed WeChat voice clips are a poor source.
  - Running out of VRAM mid-generation: split the script by paragraph, or generate per speaker and stitch the parts together.
  - Using it from your own app: the repo has script interfaces, so wrapping them in an HTTP service works.

## Local versus paid services

The article's rule of thumb:
- **Occasional use:** pay-as-you-go online services, because your time is worth more than the setup.
- **Heavy or long-form use:** local VibeVoice, because long text is where per-use billing hurts most.
- **Private recordings:** local is the only option.

The article also notes that cloning your own voice is fine, but cloning anyone else's crosses the line set by the model's terms of use.

## See Also

- [mica-voice and a local Java voice lab](mica-voice-local-voice-lab.md)
- [LocAvatar (locraftapp)](../ai-video-creation/locavatar.md)
- [CS Board (白板声画工坊)](../ai-video-creation/cs-board.md)
- [Haru-4B (Higurashi AI)](haru-4b.md): open full-duplex spoken dialogue model that listens and speaks at once
- [VoiceStudio](voicestudio.md), a local voice studio that manages many open TTS/ASR engines
- [Ming Voice (JMS1717)](ming-voice.md), a local real-time voice assistant with 5–15 s voice cloning
- [Voicebox](voicebox.md): local studio hosting nine TTS engines
- [Picking an AI voiceover model](five-ai-voiceover-models.md): MiniMax, Qwen3-TTS, ElevenLabs, Fish Speech, VibeVoice, and a consent checklist
