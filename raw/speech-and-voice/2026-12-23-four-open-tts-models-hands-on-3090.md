# 我实测了4款开源TTS模型，终于知道什么场景下该选择哪款模型了 (I tested 4 open-source TTS models and finally know which to pick for which job)

> Source: https://mp.weixin.qq.com/s/l4SSUft3z74IPZAUwCdB2A
> Collected: 2026-12-25
> Published: 2026-12-23 (WeChat account 第N个Rocky)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. All tests are the author's own, on one RTX 3090 (24G), with small sample sizes.

## Setup

- Goal: patch a misspoken line into an already-edited talking-head video with a cloned voice, and judge whether the patch is audible.
- Models: Bilibili IndexTTS-2.5, Alibaba Qwen3-TTS (0.6B Base), CosyVoice 3 (Fun-CosyVoice3-0.5B-2512), Fish Audio S2 Pro. All four have over 1.5万 GitHub stars and run locally.
- Reference clips: a 5-second clip (watching the sunset at the beach), the author's own 6-second tutorial clip, and a 5-second Mandarin male voice.
- Method: one sentence at a time, no compile acceleration; CosyVoice in FP16, the other three main models in BF16; model loaded and warmed up before timing; timing stops when the full audio is returned. 152 synthesised clips from the first three reference clips after warm-up. Each config run three times, median reported.

## Emotion control

- IndexTTS: numeric emotion sliders, e.g. low 0.70 + sad 0.15 on the same text; happy 0.85 + surprised 0.10; sad 0.55 + low 0.40. Its happy and sad takes were the easiest to tell apart, but a bit over-acted.
- CosyVoice: instruct mode in plain words, e.g. "请用非常开心、惊喜的语气说这句话"; its sad take was preferred, the happy take rushed.
- Fish: tags such as [excited], [sad] and [sigh] in the text; the author could hardly tell excited from sad.
- Qwen 0.6B Base: cloning takes a reference clip plus its transcript; it cannot take a separate emotion instruction, so it sat out the emotion test.
- Duration: on the eight-character line, IndexTTS's sad take ran 1.1 seconds longer than its happy take; Fish's two takes differed by 0.05 seconds.
- Sigh: Fish gave the clearest sigh (best on its second of three tries); CosyVoice's [sigh] barely produced one; Qwen read 唉 literally; IndexTTS sighed every time with emotion settings, but the timbre drifted.
- Changing a full stop to a question mark: Qwen's two takes were nearly identical (both 1.76 seconds); IndexTTS and Fish lifted the ending slightly.

## Speaker similarity (CAM++ against the beach reference; closer to 1 is more similar; median of three)

- CosyVoice 3: plain 0.856, with emotion or sigh tags 0.886.
- IndexTTS-2.5: plain 0.859, with emotion 0.725.
- Qwen 0.6B Base: 0.852 (kept the original sentence).
- Fish S2 Pro: plain 0.815, with sigh tag 0.820.
- The author warns 0.725 does not mean 72.5% similar, and the score says nothing about whether a sigh sounds right.
- Practical test: play the patched line with the original sentences before and after; if it is audible with eyes closed, re-record.

## Fitting a gap

- To fill an 8-second gap: IndexTTS took 7.38 seconds; CosyVoice took 11.16 seconds. Two fixes for CosyVoice: speed the whole clip to about 1.4x, or trim the 1.5 seconds of leading silence and speed the rest to about 1.21x; the second sounded more natural.
- On a pickup-message line, CosyVoice paused 4.36 seconds after "太好了"; the clip ran over 13 seconds while the other three were under six. Only one run, so not proof it always pauses.
- IndexTTS also paused 1.2 seconds mid-sentence in the replay-reminder line.

## Speed and VRAM (RTX 3090 24G; umbrella line; median of three)

- CosyVoice 3: generation 2.02 s, output 9.44 s, RTF 0.213, after load 4.69 GiB, peak 6.68 GiB.
- IndexTTS-2.5: 2.03 s, 7.11 s, RTF 0.286, 5.32 GiB, peak 5.95 GiB.
- Qwen 0.6B Base: 4.25 s, 7.92 s, RTF 0.537, 2.44 GiB, peak 2.99 GiB.
- Fish S2 Pro max_length 3072: 9.78 s, 7.80 s, RTF 1.257, 14.19 GiB, peak 15.09 GiB.
- Fish S2 Pro default max_length 32768: 40.56 s, 7.48 s, RTF 5.425, 19.22 GiB, peak 21.35 GiB.
- RTF includes silent pauses in the output, so long pauses make RTF look better.
- Long paragraph with the author's voice: CosyVoice 2.88 s, IndexTTS 3.43 s, Qwen 7.79 s, Fish 18.98 s; whole-run peak VRAM 6.88 / 6.34 / 3.79 / 16.38 GiB.
- Lowering Fish's max_length from 32768 to 3072 cut about half a minute; don't copy 3072 for long texts such as a book chapter, since reference and script share the context.

## Phone customer service (time to first sound)

- CosyVoice about 0.89 s (first chunk after 0.55 s plus 0.34 s of leading silence in the audio), IndexTTS 1.76 s, Qwen 3.09 s, Fish 6.72 s.
- CosyVoice streams: it split the sentence into three chunks; Qwen returned the whole sentence; the other two used chunked output. Times exclude network, speech recognition and answer generation.

## Licences (the four weights used)

- Qwen3-TTS-12Hz-0.6B-Base: Apache 2.0, commercial use allowed; ship the licence and mark changes if delivering weights.
- Fun-CosyVoice3-0.5B-2512: Apache 2.0, same.
- IndexTTS-2.5: bilibili Model Use License Agreement, conditionally commercial: needs separate written permission if you or an affiliate had over 1亿 monthly active users last month or over 10亿元 revenue last year; works made from outputs count as derivatives; downstream must be bound by contract; may not be used to improve other commercial AI models.
- Fish Audio S2 Pro: Fish Audio Research License, not commercial by default; paid client dubbing or internal commercial use needs a separate written licence; your rights in the generated audio don't replace the model licence.
- Consent: tell the voice owner what the recording will be used for; agreeing to a test is not agreeing to a brand ad.

## Author's picks

- Patching their own tutorials: CosyVoice. Emotional lines for the avatar: IndexTTS. Phone customer service: CosyVoice 3 (fastest first sound, commercial use allowed). Low VRAM: Qwen 0.6B. Best sigh: Fish, but commercial use needs a signed licence.
- Lip-synced avatar video (MiniMax H3 via the author's own platform) took 2 minutes 20 seconds for five seconds of video, while the CosyVoice audio took under a second, so listen to the audio before generating video.
