# Edge-TTS 读稿总是生硬塑料？我搓了个开源调音台，一键变成央视纪录片感 (Edge-TTS sounds plastic? An open-source mixing desk for a CCTV-documentary feel)

> Source: https://mp.weixin.qq.com/s/pXNpZHFKeQ7Mzo6h3TQ9Rg
> Collected: 2026-12-22
> Published: 2026-12-12 (WeChat account Tilo的硅基生活; the author is the tool's creator)

> **Note:** The full article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. The article's audio demos were not evaluated.

## Facts the wiki cites

- Motivation: a Blender 3D explainer of a Warring States bronze mirror was cheapened by a free Edge-TTS voiceover: rushed pace, harsh sibilance, a plastic electronic feel. Edge-TTS tool authors mostly only adjust speed (the free Microsoft endpoint locks advanced pauses and emotion tags), while broadcast engineers hand-tune real voices in pro software; nobody had built automated mastering for free Edge-TTS.
- Three demos: museum artefact narration (national-treasure baritone, aiming for the feel of 《如果国宝会说话》); exhibition-proposal film (crisp tech male voice); art-gallery guide (warm female voice: instead of the default 晓晓 (Xiaoxiao), which sounds like a navigation or customer-service announcer, uses Microsoft's newer multilingual expressive female voice Ava).
- No LLM at runtime: an LLM only helped find parameters during development; the released program uses zero LLM API and zero tokens; it is a fixed local Python mixing desk. Paste unbroken text, click once.
- Knob 1, spacing: default Edge-TTS runs 5.4 characters per second with messy leading and trailing silence. The program splits text at punctuation into lung-sized sentences, synthesises each, trims dead silence leaving only 0.04 s of breath edge, then re-spaces by punctuation: comma 0.5 s, semicolon 0.7 s, full stop 1.0 s, paragraph 1.4 s.
- Knob 2, speed and pitch: choose the base voice (lower pitch for heritage male; Ava for female), then count the sentences: steady start, more unhurried later, the last sentence slows, pitch drops slightly and the tail fades softly.
- Knob 3, tone: like car-stereo EQ sliders: cut below 80 Hz, lift 170 Hz chest warmth a little, smooth 3000 Hz plastic nasality and 6800 Hz harsh sibilance; then add three very faint copies delayed 20 to 50 thousandths of a second (only 6%), heard not as echo but as a wood-panelled studio.
- Knob 4, music doesn't steal the show: background music sits a dozen-plus dB under the voice; scanning the voice track, 0.12 s before speech starts the music is pressed down further and the voice mid-range is cleared; in breath gaps the music lifts slightly; final loudness locked at -14 LUFS broadcast standard.
- MIT on GitHub: github.com/waytosea-oss/cctv-voice-mastering. A free hosted trial (3 per person, no login, master and subtitles downloadable) at studio.trigger-tech.fun/voice/.
- Three uses: local web desk (python app.py, Python and FFmpeg; paste unbroken Chinese; outputs a per-sentence speed and breath-gap table; or upload your own dry voice or commercial TTS WAV to master); agent skill (copy skills/documentary-voice-mastering into Claude Code, Cursor, Codex or Antigravity skills); CLI batch (voice_mastering.py with JSON batches).
- The author is an exhibition planner who also helps companies bring AI into real workflows.
