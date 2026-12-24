# 61B 只激活 3.9B！ZONOS3-Small 开源！ (61B with only 3.9B active: ZONOS3-Small is open source)

> Source: https://mp.weixin.qq.com/s/ZrJ7Mad2JHjBx7jpPitAyw
> Collected: 2026-12-24
> Published: 2026-12-24 (WeChat account oldpan博客; image post with caption)

> **Note:** The caption is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers.

## Facts the wiki cites

- Despite the name, 610 亿 (61 billion) parameters; Zyphra open-sourced it under Apache 2.0; 39 亿 (3.9 billion) active per token; unifies TTS, ASR and audio understanding (Omni).
- Write laughter, whispers, anger, pauses or background sounds and it performs them; given a recording, it can transcribe with speaker, emotion, breathing and background tags, then re-perform the tagged text as audio with the same model.
- Architecture close to an efficient LLM: 48 layers, 36 Gated DeltaNet + 12 global attention, 256 experts with 8 chosen per token; input audio for understanding and transcription compressed 8 times; officially about 5 times faster ASR/Omni prefill.
- ZTTS2-Eval 35-language clean set WER 4.84%, lowest of 23 full-coverage systems; Chinese-English subset 2.52%. Hugging Face multilingual ASR leaderboard: third overall, first among open-weight models.
- Big Bench Audio 79.4% standalone, 99.1% when connected to Qwen4-35B-A3B; the latter is a tool-collaboration score, not the single model's.
- Deployment: SGLang day-one support, unified OpenAI-style interface, streaming text and audio in and out. BF16 backbone on two H100s with the codec on a third; official single-request TTS RTF 0.17 (about 5.9 times real time), streaming first audio 0.28 seconds. INT8 expert weights about 58 GB, deployable on one 80GB GPU.
- Voice agents: in a ZONOS3-Small → text LLM → ZONOS3-Small cascade, the time from the user finishing speaking to the first audio is only 0.6～0.85 seconds.
- What is released is a Base checkpoint; the post-trained version is not out yet. Small is a server-class model; don't confuse it with Mini, which runs in real time on phones.
- The author's view: the point is not replacing the LLM but letting a voice agent pass how something was said to the LLM, so it can decide how to answer and in what tone.
