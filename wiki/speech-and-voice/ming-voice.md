# Ming Voice (JMS1717/ming-voice)

> Sources: JMS1717, JMS1717/ming-voice README, collected 2026-12-18; 掘金GitHub, 开源！实时语音助手从云端搬回本地，0.23 秒应答, 2026-11-06
> Raw: [ming-voice-readme](../../raw/speech-and-voice/ming-voice-readme.md); [2026-11-06-ming-voice-local-realtime-voice-assistant](../../raw/speech-and-voice/2026-11-06-ming-voice-local-realtime-voice-assistant.md)
> Updated: 2026-12-31

## Overview

Ming Voice is an MIT-licensed, fully local, always-on voice assistant. It was built for AMD Radeon GPUs (NVIDIA experimental) and runs on Linux or on Windows through WSL2. It wraps inclusionAI's Ming-3.0-audio-tiny, an MIT speech-to-speech model:
- a 9.3B MoE with 128 experts and 2.7B active per step;
- split into a **Thinker** that hears and reasons and a **Talker** that speaks.

Audio goes in and audio comes out of one model, with no separate ASR → LLM → TTS chain. The headline number is **~0.23 s** median from the end of your sentence to the first sound of the reply, measured on a Radeon RX 7900 XTX (24 GB). No audio leaves the machine; only search terms and place names go to search providers and Open-Meteo.

When the WeChat article was written in early November, the repo had 395 star. It was the work of one author who pushed 46 commits in 9 days. The article's verdict: the feature list matters less than the kernel work behind the speed.

## Where the 0.23 s comes from

Most of the speed comes from hiding work inside your end-of-turn pause (「把该算的东西挪到你说话的间隙里去算」).

- **Speculative replies with rollback.** Generation starts 32 ms after a likely end of speech, while it keeps listening. If you carry on talking, the speculative reply is discarded via snapshot/restore and your whole utterance is answered as one turn.
- **Smart turn detection.** Pipecat's Smart Turn v3 reads wording and intonation. It ends the turn after a 200 ms pause when you have clearly finished and waits up to 1.5 s when you sound mid-sentence. A fixed silence timeout would either cut you off or feel sluggish.
- **Echo guard.** It correlates the mic signal with the audio it is playing, so its own voice through a speakerphone cannot interrupt it but yours can.
- **Hand-written kernels on ROCm:**
  - rocBLAS's small-M biased GEMMs (~45 µs) were replaced with fused Triton kernels (~20 µs);
  - the reference MoE prefill launched ~5 kernels per active expert per layer plus a host sync (~120 ms per turn) and now takes ~15 ms;
  - every per-token step is captured as a HIP graph (8.7 ms/token).
- **The Talker** (Qwen2 + 10-step flow-matching DiT + AudioVAE) gets fused RMSNorm/bias/activation, a static KV cache and streaming VAE decode.

Other README figures: Thinker ~115 tokens/s with the first token ~80 ms after a short turn; Talker ~0.3× real time; 1.0% word error rate when its speech is transcribed back. The OpenAI-compatible `/v1/audio/speech` endpoint gives first audio after ~0.12 s.

## What it can do

- **Tools:**
  - web search (DuckDuckGo with no key, Brave or Keenable optional) and weather via Open-Meteo;
  - calculator and clock;
  - timers that ring again until answered and survive restarts;
  - shopping and to-do lists;
  - a memory of up to 40 facts given to the model every conversation.
- **Integrations:**
  - **Home Assistant:** it reads the device, area and entity registries and resolves "the lights" by room;
  - Jellyfin playback;
  - hand-off of bigger jobs to a Hermes Agent.
- **Ways to use it:**
  - hands-free, push-to-talk or wake word ("Hey Ming");
  - an always-on client with the PC's own mic and speakers;
  - a phone over LAN HTTPS (QR code, access key);
  - Home Assistant's Assist pipelines through a Wyoming bridge. That route waits until you stop speaking and cannot be interrupted, so it is slower than the native app.
- **Voices:** 7 built-in voices (including a Jarvis butler persona with an original designed voice) plus voice cloning from a 5–15 s sample. English and Chinese only.
- **Guard rails, aimed at stopping the model from lying (「作者在防模型嘴上撒谎」):**
  - tools that change state never run for a speculative reply;
  - unlocking, opening a garage or gate, and disarming an alarm are confirmed first;
  - a reply that claims it cannot get real-time data is caught and turned into a real search;
  - a reply that says it changed a list without calling the tool gets the call made for it.
- **OpenAI-compatible API:** speech, transcription, and chat with audio in and out.

## Requirements and limits

- **GPU with 16 GB+ VRAM.** About 20.5 GB in bf16; cards under 23 GB switch automatically to int8 experts (~12.5 GB). 12 GB cards do not fit.
  - AMD: RX 6800 or newer. On Linux only the kernel's `amdgpu` driver is needed, because PyTorch brings ROCm 7.2.
  - NVIDIA: RTX 30 series or newer. The article (November) said NVIDIA was experimental and untested on 16 GB cards. The current README lists RTX 30+ cards and cites an RTX 4090 community report, but still calls NVIDIA experimental.
  - No Apple Silicon: the model's Triton kernels (flash-linear-attention) do not run on Apple GPUs.
- **Disk and install:** ~30 GB free disk, including a ~20 GB model download. One-line installers: `install.sh` on Linux, `install.ps1` on Windows. They can be rerun and skip finished steps.
- **One live conversation per machine.** For a speaker in every room, use HA voice satellites, which take turns on the GPU.
- **Installer fixes the article highlights:**
  - `MALLOC_ARENA_MAX=2` stops audio buffers fragmenting (+50M per conversation otherwise);
  - `TORCHINDUCTOR_COMPILE_THREADS=1` avoids 16 idle compile processes using 0.6G.

Added in the README since the article:
- Docker images (`:cuda` and `:rocm`);
- an experimental backend on LiquidAI LFM3-Audio-2B (about 4.2 GB, LFM Open License), which generates text and then voices it.

## See Also

- [Haru-4B (Higurashi AI)](haru-4b.md), a native full-duplex speech model, where Ming Voice instead fakes fluid turn-taking with speculation and rollback
- [VibeVoice (Microsoft)](vibevoice.md), local TTS and voice cloning
- [VoiceStudio (debpalash)](voicestudio.md), a local-first voice studio
- [mica-voice and a local Java voice lab](mica-voice-local-voice-lab.md)
- [TinyASR](tinyasr.md): Telegram's offline speech-to-text, ~30–38 MB per language, 75 languages, Apache-2.0; weak on English meetings
