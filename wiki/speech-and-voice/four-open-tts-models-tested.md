# Four open TTS models tested on one RTX 3090: IndexTTS-2.5, CosyVoice 3, Qwen3-TTS 0.6B, Fish S2 Pro

> Sources: 第N个Rocky (WeChat), "我实测了4款开源TTS模型，终于知道什么场景下该选择哪款模型了", 2026-12-23
> Raw: [2026-12-23-four-open-tts-models-hands-on-3090](../../raw/speech-and-voice/2026-12-23-four-open-tts-models-hands-on-3090.md)
> Updated: 2026-12-31

## Overview

A creator wanted to **patch one misspoken line into an already-edited video with their own cloned voice**, without setting up the mic again. They ran four open TTS models on one RTX 3090 (24 GB):
- Bilibili's **IndexTTS-2.5**;
- Alibaba's **Qwen3-TTS** (0.6B Base);
- **CosyVoice 3** (Fun-CosyVoice3-0.5B-2512);
- Fish Audio's **S2 Pro**.

All four have over 15k GitHub stars and run locally. The test question: can you hear the patch?

It's one person's hands-on test with a few reference clips and three runs per setting (medians reported). It's **practical evidence, not a benchmark**, and the author flags single-run results as such.

## Results at a glance

| | CosyVoice 3 | IndexTTS-2.5 | Qwen3-TTS 0.6B Base | Fish S2 Pro |
|---|---|---|---|---|
| Emotion control | plain-language instruct mode | numeric sliders (happy, sad, low, surprised…) | none in Base cloning (needs reference audio and transcript) | inline tags `[excited]`, `[sad]`, `[sigh]` |
| Best at | speed, streaming, fitting edits | clearly different emotional takes | low VRAM, keeping your accent | a natural sigh |
| Generation time, one line | 2.02 s | 2.03 s | 4.25 s | 9.78 s (with `max_length` 3072) |
| RTF | 0.213 | 0.286 | 0.537 | 1.257 |
| Peak VRAM, one line | 6.68 GiB | 5.95 GiB | 2.99 GiB | 15.09 GiB |
| Time to first sound (phone line) | about 0.89 s | 1.76 s | 3.09 s | 6.72 s |
| Speaker similarity, plain → with emotion or sigh (CAM++) | 0.856 → 0.886 | 0.859 → **0.725** | 0.852 | 0.815 → 0.820 |
| Weights licence | Apache 2.0 | bilibili Model Use License (conditional) | Apache 2.0 | Fish Audio Research License (**not commercial by default**) |

## What the tests showed

- **Emotion has a timbre cost.** IndexTTS's emotional takes were the easiest to tell apart, though a little over-acted. But adding emotion dropped its speaker similarity from 0.859 to 0.725, and the author heard it as a different person. Fish and CosyVoice kept the voice when given sigh or emotion tags. The author warns that 0.725 doesn't mean "72.5% similar", and that the score can't tell you whether a sigh sounds right.
- **Emotion changes duration.** On an eight-character line, IndexTTS's sad take ran 1.1 seconds longer than its happy one. Fish's two takes differed by 0.05 seconds.
- **Punctuation is a free lever, sometimes.** Switching a full stop to a question mark lifted the ending a little in IndexTTS and Fish, and changed nothing in Qwen.
- **Pauses break timing.** In one case CosyVoice paused 4.36 seconds mid-sentence (one run only), and IndexTTS paused 1.2 seconds in another line.
  - **Fitting an 8-second gap:** IndexTTS's take took 7.38 seconds, CosyVoice's 11.16 seconds.
  - **Trim, then speed up.** Cutting CosyVoice's 1.5 seconds of leading silence and speeding the rest to about 1.21x sounded better than speeding the whole clip to about 1.4x.
- **RTF flatters long pauses.** RTF counts silence in the output, so a slow, pausy take can look fast.
- **Fish's context setting matters.** The default `max_length` of 32768 loaded at 19.22 GiB and took 40.56 seconds for a seven-second line. 3072 cut that to 9.78 seconds. Don't copy 3072 for long texts such as a book chapter, though: the reference audio and the script share the context.
- **Streaming wins phone use.** CosyVoice returned its first chunk after 0.55 seconds and was audible at about 0.89 seconds while the rest was still generating. These times exclude network, speech recognition and answer generation.

## Which to pick

The author's choices:
- **Patching your own narration:** CosyVoice 3. It's fast enough to change a word and re-listen, and a long paragraph took under 3 seconds.
- **Emotional lines for an avatar:** IndexTTS-2.5. Check that the timbre hasn't drifted.
- **Phone customer service:** CosyVoice 3, for the fastest first sound plus commercial-friendly weights.
- **Tight VRAM:** Qwen3-TTS 0.6B, which peaked under 4 GiB even on long text. Leave room for other apps.
- **The best sigh:** Fish S2 Pro, but only with a signed commercial licence for paid work.

The author's acid test for a patch: **play it between the original sentences before and after.** If you can hear the seam with your eyes closed, re-record.

## Licences before client work

- **Qwen3-TTS-12Hz-0.6B-Base and Fun-CosyVoice3-0.5B-2512:** Apache 2.0, commercial use allowed. If you deliver the weights, ship the licence, mark your changes and keep the notices.
- **IndexTTS-2.5, bilibili Model Use License:** commercial with conditions.
  - You need written permission if you or an affiliate had over 1亿 monthly active users last month or over 10亿元 revenue last year.
  - Works made from outputs count as derivatives, and downstream users must be bound by contract.
  - You may not use it to improve other commercial AI models.
- **Fish Audio S2 Pro, Fish Audio Research License:** non-commercial evaluation by default. Paid dubbing for a client, or internal commercial use, needs a separate written licence. Owning the generated audio doesn't replace that.
- **Consent:** tell the voice owner exactly what the recording is for. Agreeing to a test isn't agreeing to a brand ad.
- **Then the avatar.** In the author's pipeline the audio took under a second, but the lip-synced avatar video (MiniMax H3) took 2 minutes 20 seconds for five seconds. Approve the audio first, because every word change means redoing the lip sync.

## See Also

- [Picking an AI voiceover model: five options and a consent checklist](five-ai-voiceover-models.md)
- [Voicebox](voicebox.md): bundles Qwen3-TTS and other engines behind one interface
- [VoiceStudio](voicestudio.md)
- [ZONOS3-Small](zonos3-small.md)
- [talkinghead](../ai-video-creation/talkinghead.md): photo + speech → lip-synced talking video
- [MiniMax H3](../ai-video-creation/minimax-h3.md)
- [Local short-film pipeline on one 16 GB GPU](../ai-video-creation/local-16gb-short-film-pipeline.md): Z-Image-Turbo → H3 in Tela (INT4, 4-step AnyFlow2, ~127 s/shot) → CosyVoice2; run jobs one at a time
- [Four lightweight local TTS models](four-lightweight-local-tts.md): MiliTTS (~5 MB), NeuTTS Mini 1, Pokka Mini, M5-TTS (dialects); no GPU needed
