# lemo-animi README (excerpt)

> Source: https://github.com/lemomo-ai/lemo-animi (README.md and LICENSE at commit 13f11846500b184ff53aaaa2023b723b01ea6f3e, 2026-11-23)
> Collected: 2026-12-21
> Published: unknown

> **Note:** The project is licensed CC BY-NC 4.0 with additional terms, not compatible with this repo's MIT licence, and the README carries a contact address; so this is a paraphrased excerpt with names and numbers verbatim and a few short quotes.

## Facts

- Tagline: "Stop-motion shorts from one line, made with Codex." Claude Code with an image model works too. First release still in development.
- Pipeline: writes story and shot list; draws puppets, sets and action sheets in one of eight materials with Codex's built-in image generation; cuts them out and moves them in code frame by frame; scores the film from real instrument samples; adds foley; opens a review page.
- Eight styles, each a fixed package under `plugin/skills/lemo-animi/styles/<id>/` (prompt templates, lighting, camera grammar, score and foley): clay, papercraft, tin, felt, cardboard, wood (puppet), crochet, patchwork. Sample films include Bobo's Pancake (clay), The Swimming Lighthouse (papercraft), Cardboard Moon Landing (cardboard), Under the Lamp (wood). Every sample made from one sentence with Chinese narration and subtitles.
- Steps: (1) asks everything at once — style, story, length, size, narration, title cards — defaults first; (2) plans: story skeleton with seconds per part (setup, three tries, a low point, the turn), beats, shot list, image list; (3) generates character sheets, backgrounds, 8-cell action sheets and 2×2 close-up sheets on transparent backgrounds; (4) animates in code: cells timed on twos (or threes), camera moves, contact shadows, light and grade — "Nothing is drawn by a video model."; (5) original score from instrument samples, foley on every contact, optional narration and subtitles; (6) local review page.
- Length table: 20 s → 2–4 shots, ~10–14 images; 40 s (default) → 5–8 shots, ~20–26 images; 60 s → 6–12 shots, ~30–38 images; 2 min → 12–22 shots, ~55–68 images.
- Requirements: macOS or Linux, ffmpeg, Python 3.11–3.13 or uv. Install in Codex: `codex plugin marketplace add lemomo-ai/lemo-animi`, `codex plugin add lemo-animi@lemomo-ai`. Claude Code: `/plugin install lemo-animi --marketplace lemomo-ai/lemo-animi`; recommends auto permission mode because a film runs a few hundred commands. Claude can't draw: images come from Codex on the same machine (default) or an experimental image adapter script; other models not tuned; a tool without transparent backgrounds needs the optional cut-out model (0.97 GB) with worse edges.
- First film needs about 1.7 GB: Python environment (about 300 MB) and instrument samples (about 1.4 GB, resumable) in `~/lemo-animi-env`; shared by Codex and Claude Code.
- Recommended models in Codex: GPT-6.2 Sol or GPT-6.2 Astra at High reasoning or above; GPT-6.1 Sol and GPT-6 Astra also work.
- Review page: Space plays/pauses, arrow keys step one frame, Enter writes a note attached to time, frame and shot; Send to agent; the agent replies under each note and makes a new version; Approve delivers.
- Output: `out/<name>.mp4`, 1920×1080 default (1080×1920 portrait, 1080×1080 square), 24 fps, 40 s default; `production-log.md` with plan and self-review; `out/contact.jpg`; `.srt` when narrated.
- Narration uses Microsoft Edge online voices, so narration text is sent to Microsoft's speech service.
- Licence: CC BY-NC 4.0. Non-commercial use free with credit "lemo-animi by Lemomo (LemoLab)". Commercial use — including using films made with it commercially (advertising, client work, monetised channels, products) — needs a commercial licence. Additional permission: individual creators whose creator income over the last 12 months is no more than CNY 50,000 (USD 7,000) may monetise films on their own accounts, with credit; client work excluded. Copyright held by SecondFirst Pty Ltd, trading as LemoLab, since 23 November 2026.
- Sibling projects: lemo-opuscar (99 film styles made in code), lemo-wake (one picture to a seamless ~5 s loop).
