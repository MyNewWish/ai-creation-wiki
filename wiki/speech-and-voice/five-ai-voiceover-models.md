# Picking an AI voiceover model: five options and a consent checklist

> Sources: ITBOX (WeChat), "AI 配音 5 个模型", 2026-11-13
> Raw: [2026-11-13-five-ai-voiceover-models](../../raw/speech-and-voice/2026-11-13-five-ai-voiceover-models.md)
> Updated: 2026-12-31

## Overview

This is a short buyer's guide for voiceover: audiobooks, talking-head videos, podcasts. Its premise is that **the expensive part is trial-and-error time, not tool cost**, so pick one model by need and get 30 seconds of audio working before collecting more.

## The five

| Model | Type | Strength (per post) | Good for |
|---|---|---|---|
| MiniMax Speech ([minimax.io/audio](https://minimax.io/audio)) | hosted | strongest in Chinese; voice cloning and long-text TTS | novels, audiobooks, short-video voiceover |
| [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) | open source (Tongyi) | multilingual, cloning, **self-deployable** | Chinese content you want to host or modify |
| ElevenLabs ([elevenlabs.io](https://elevenlabs.io)) | hosted | most human: naturalness, emotion, tone | story narration, audiobooks |
| [Fish Speech](https://github.com/fishaudio/fish-speech) | open source | cloning, multilingual, emotion, streaming | local deployment |
| [VibeVoice](vibevoice.md) (Microsoft) | open source | very long audio and multi-speaker dialogue | podcasts, interviews |

## Quick pick

- **Mainly Chinese:** MiniMax or Qwen3-TTS.
- **Must sound human:** ElevenLabs.
- **Must run locally:** Fish Speech.
- **Very long or several speakers:** VibeVoice.
- **Want to modify or build on it:** Qwen3-TTS or Fish Speech, because their weights are open.

If you want several local engines behind one interface, [Voicebox](voicebox.md) bundles Qwen3-TTS among nine engines, and [VoiceStudio](voicestudio.md) is a similar local studio.

## Before you clone: four rules and three questions

The post spends as much space on consent as on models.

1. **Get authorisation.** Cloning a real person needs their consent. Verbal agreement is not enough, so keep a written record.
2. **Check commercial terms separately.** Open source does not mean commercially usable: confirm the **weights licence** and the **platform terms** one by one. The post calls this the most often overlooked rule. Voicebox shows the problem: its code is MIT, but one of its engines, OmniVoice, has non-commercial weights.
3. **Leave celebrity voices alone.** They are the most contested, and commercial use is basically out.
4. **Don't impersonate.** For fake endorsements, fraud or misleading audio, the responsibility is the publisher's, not the model's.

Before uploading anything, ask three questions:

- Did the voice's owner know and agree?
- Can you stand behind the use (commercial, public or private)?
- Do the platform's terms allow real-person voice clones?

If you can't answer one of them, don't upload.

## See Also

- [VibeVoice](vibevoice.md)
- [Voicebox](voicebox.md): local studio with nine engines and its own responsible-use rules
- [VoiceStudio](voicestudio.md)
- [Haru-4B](haru-4b.md): open full-duplex spoken dialogue
- [cctv-voice-mastering](cctv-voice-mastering.md): local DSP chain (breath gaps, broadcast EQ, 120 ms look-ahead ducking, -14 LUFS) to master any TTS voiceover
- [Four open TTS models tested on one RTX 3090](four-open-tts-models-tested.md): IndexTTS-2.5, CosyVoice 3, Qwen3-TTS 0.6B, Fish S2 Pro; emotion, timbre drift, speed, VRAM, licences
- [Four lightweight local TTS models](four-lightweight-local-tts.md): MiliTTS (~5 MB), NeuTTS Mini 1, Pokka Mini, M5-TTS (dialects); no GPU needed
