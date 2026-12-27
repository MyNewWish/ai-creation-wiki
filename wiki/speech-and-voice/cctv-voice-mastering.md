# cctv-voice-mastering: broadcast-style mastering that makes free Edge-TTS sound like a documentary

> Sources: Tilo (waytosea-oss), cctv-voice-mastering GitHub README and voice_mastering.py, collected 2026-12-22; Tilo的硅基生活 (WeChat), "Edge-TTS 读稿总是生硬塑料？我搓了个开源调音台，一键变成央视纪录片感", 2026-12-12 (by the tool's author)
> Raw: [cctv-voice-mastering-readme](../../raw/speech-and-voice/cctv-voice-mastering-readme.md); [2026-12-12-edge-tts-documentary-voice-mastering](../../raw/speech-and-voice/2026-12-12-edge-tts-documentary-voice-mastering.md)
> Updated: 2026-12-27

## Overview

cctv-voice-mastering (waytosea-oss/cctv-voice-mastering, MIT) is a small, **fully local, deterministic** audio chain. It takes the free Microsoft **Edge-TTS** voices, or any dry voice WAV, and gives them the paced, warm, studio feel of a Chinese TV documentary.

There is **no LLM at runtime and no token cost**. The author used an LLM only to find the parameters, then fixed them in Python DSP. At collection it was tiny: 9 stars, created 2026-12-10. It is worth a page for the recipe, which is reusable with any TTS.

The author, an exhibition planner, built it after a free Edge-TTS voiceover cheapened a Blender explainer about a bronze mirror. The voice was rushed and sibilant, with a "plastic" feel. Free Edge-TTS doesn't expose advanced pause or emotion tags, so most wrapper tools only change the speed.

## The four knobs

1. **Spacing.**
   - Default Edge-TTS runs at about 5.4 characters per second, with uneven silence at each end.
   - Text is split at punctuation into breath-sized sentences, and each is synthesised separately.
   - Dead silence is trimmed to a 0.04 s edge, then gaps are rebuilt by punctuation: comma 0.5 s, semicolon 0.7 s, full stop 1.0 s, paragraph 1.4 s.
2. **Speed and pitch arc.** Each preset starts slightly slow, and the sentences ease off toward the end. The last line slows further, drops a little in pitch and fades out. The warm-female preset goes from -7% to -14% with a 220 ms cosine fade.
3. **Tone.**
   - A high-pass filter cuts low-end mud.
   - EQ adds chest warmth around 155–185 Hz, adjusts presence around 3 kHz, and tames sibilance around 6.6–7 kHz.
   - Three very faint early reflections (20–50 ms, about 6% of the level) fake a wood-panelled booth without audible echo.
4. **Music ducking.**
   - Background music sits well under the voice.
   - A **120 ms look-ahead sidechain** pushes it down further just *before* each phrase starts, by about -6.2 to -7.5 dB, and clears the voice's mid-range.
   - The music lifts again in breath gaps.
   - A two-pass EBU R128 master hits **-14.0 LUFS**, true peak ≤ -1.2 dBTP.

## Presets

| Preset | For | Edge-TTS voice | Rate / pitch | EQ highlights |
|---|---|---|---|---|
| `heritage` (default) | museum and history documentary | zh-CN-YunyangNeural | -6% / -2Hz | 165 Hz +1.8 dB, 3.1 kHz +1.6 dB, 6.8 kHz -2.2 dB |
| `tech_pavilion` | tech exhibition and proposal films | zh-CN-YunyangNeural | -2% / -1Hz | 155 Hz +1.4 dB, 3.4 kHz +2.0 dB, 7.0 kHz -2.0 dB |
| `warm_curator` | art gallery and heritage guide | en-US-AvaMultilingualNeural | -7% to -14% | 185 Hz +2.2 dB, 2.95 kHz -1.9 dB, 6.6 kHz -2.8 dB, 10.8 kHz +1.8 dB air |
| `science_story` | popular science, reviews | zh-CN-YunxiNeural | -4% / -1Hz | 175 Hz +1.3 dB, 3.1 kHz +1.5 dB, 6.9 kHz -2.2 dB |

**Tip from the article:** for a warm Chinese female narrator, skip the default 晓晓 (Xiaoxiao), which sounds like a navigation or customer-service announcer. Use the multilingual **Ava** voice instead; the README adds a Chinese-anchor guard so Ava reads Chinese correctly.

**Article versus README:** the article describes smoothing both 3000 Hz and 6800 Hz. In the README, only `warm_curator` cuts near 3 kHz; the other presets *boost* around 3.1–3.4 kHz for diction.

## Three ways to use it

- **Local web desk.** Install Python, ffmpeg and four pip packages, then run `python app.py` and open port 7860.
  - Paste unbroken text and pick a preset. You can optionally drop in music.
  - The download is a zip with `mix_master.wav`, `voice_master.wav`, `subtitles.srt` and `timeline.json`.
  - You can upload your own dry voice or a commercial TTS WAV to master it instead.
- **Agent skill.** Copy `skills/documentary-voice-mastering` into Claude Code, Codex, Cursor or Antigravity, then ask in Chinese, for example "央视配音，科技馆风".
- **CLI.** `voice_mastering.py --preset … --bgm …` takes JSON batches, for video pipelines.

There is also a free hosted trial (3 runs per person) on the author's server.

## Licence caveat

The code is MIT, but **Edge-TTS calls Microsoft's online read-aloud endpoint**. The README limits that to personal learning, demos and prototypes. For commercial release, feed in your own recorded voice or a licensed TTS WAV through `--voice-wav` or the upload mode.

## Related

- [Five AI voiceover models](five-ai-voiceover-models.md), [VoiceStudio](voicestudio.md), [Voicebox](voicebox.md) and [VibeVoice](vibevoice.md) generate the voice. This tool only **masters** it, so it can sit after any of them.
- [Seven agent skills for explainer video](../ai-video-creation/seven-video-ai-skills.md) are explainer-video skills whose voiceovers could go through this chain.

## See Also

- [Five AI voiceover models](five-ai-voiceover-models.md)
- [VoiceStudio](voicestudio.md)
- [Voicebox](voicebox.md)
- [VibeVoice](vibevoice.md)
- [Seven agent skills for explainer and motion video](../ai-video-creation/seven-video-ai-skills.md)
- [earshot](earshot.md): sound effects rendered in code for agents, to sit under the narration
- [ZONOS3-Small](zonos3-small.md): Apache-2.0 61B-MoE (3.9B active) for expressive TTS, tagged ASR and audio understanding
- [explainer-video](../ai-video-creation/explainer-video.md): 133 YouTube-explainer styles rendered in pure Three.js/Canvas code, 16:9 and 9:16
