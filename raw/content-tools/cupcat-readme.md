# CupCat (哈基杯) README, INSTALL, SECURITY and skill notes

> Source: https://github.com/guigulaoshi/cupcat (commit 358b51fb1cd9188878ac955495d0fa5b3d33e64c, 2026-12-24 UTC; stars, licence and dates from GitHub search)
> Collected: 2026-12-24
> Published: Unknown

> **Note:** MIT-licensed (Copyright (c) 2026 CatBox contributors). README.md, INSTALL.md, the English half of SECURITY.md and templates/vibecut/README.md are snapshots with images and HTML markup removed. The last section is the collector's English paraphrase of Chinese skill files, not original text. Repository metadata at collection: 71 stars, 11 forks, 0 open issues, JavaScript, created 2026-12-20, last push 2026-12-24.

## README.md

### CupCat

**A local AI video studio for solo creators.**

Edit videos by chatting on a real timeline, record voiceovers or talking heads with a built-in teleprompter, multistream to six platforms at once with a unified chat feed, and track all your analytics on one screen.

MIT licensed · Works best inside [CatBox](https://github.com/guigulaoshi/catbox) (for dedicated pages and one-click updates) · Supports Claude Code, Codex, and Antigravity · macOS (on Windows, the video editor works standalone)

#### Quick start

Tell your agent:

> Install github.com/guigulaoshi/cupcat into my CatBox and open the video editor.

#### Edit videos by chatting

Say things like *"cut out the pauses, add subtitles, and move the bamboo shot to second."* Your agent edits a real timeline (OpenTimelineIO) right in front of you, and whenever you want to fine-tune a cut by hand, just drag it directly on the timeline.

#### Multistream to six platforms at once

Go live on Douyin, Bilibili, Xiaohongshu, WeChat Channels, YouTube, and TikTok from one studio window. Comments and gifts from every platform flow into a single feed—drag any comment onto the screen when you want to answer it on air.

#### All your stats in one place

See your followers, views, and likes across all six platforms on one page. When you publish the same video to multiple platforms, CupCat groups them into a single row so you can compare performance side by side at a glance.

#### Everything stays on your disk

Your raw footage, project files, and platform logins all stay on your own computer—nothing is uploaded to a third-party studio server.

[Install guide](INSTALL.md) · [简体中文](README.zh.md) · [MIT License](LICENSE)

## INSTALL.md

### Installing CupCat

CupCat is a set of [CatBox](https://github.com/guigulaoshi/catbox) templates:

| Template | Folder | Pages | What it is |
|---|---|---|---|
| CupCat | `templates/media/` | Stats, Past streams, Settings | The parent: shared database and local services, followers and views from every platform, posting calendar |
| Live | `templates/live/` | Live, Settings | A chat under CupCat: go live on several platforms at once (OBS), one feed for all comments and gifts, put them on screen |
| Edit | `templates/vibecut/` | Edit, Record, Materials | A chat under CupCat, one per video: agent-driven editing and teleprompter recording on an OpenTimelineIO timeline; also runs without CatBox |
| Script review | `skills/video-writing/` | — | Reviews a script: is the opening strong, is it well structured and backed up |

Everything runs on your computer. Platform logins and Google access live in CatBox under Settings › Connections.

#### Requirements

- macOS, Node.js 22.13+, Python 3, [CatBox](https://github.com/guigulaoshi/catbox). On Windows only the editor works, standalone (see `templates/vibecut/SKILL.md`).
- Live streaming also needs OBS Studio (WebSocket server on, with a password), the obs-shaderfilter plugin, and `brew install mediamtx ffmpeg`.
- The editor needs `ffmpeg` and Chrome or Edge (used in the background to draw subtitles on export). The agent is whichever of Claude Code, Codex or Antigravity you are signed in to.

#### Install

```bash
git clone https://github.com/guigulaoshi/cupcat.git $HOME/CupCat
node $HOME/CupCat/install.mjs      # links into the CatBox you're using (run from one of its chats; otherwise $HOME/CatBox) and creates the CupCat chat (editor only on Windows); for another CatBox add `--port <its main port>` or pass its root, which wins over inherited variables
```

Open the CupCat chat in the CatBox sidebar. Its pages (Stats, Past streams, Settings) start their services on their own; create Live and Edit chats under it with "+ New chat". Fill in your profile and live rooms in Settings, then sign in to the platforms you use in CatBox under Settings › Connections.

Editor only: `node templates/vibecut/server.mjs --dir <video folder>` (see [templates/vibecut/README.md](templates/vibecut/README.md)).

Noise removal (DeepFilterNet3), voice separation, background removal and local transcription use local models that are not installed by default. Without them the agent skips that step and tells you; trimming, subtitles and export still work. To see what is ready:

```bash
node templates/vibecut/features/check.mjs            # shows each feature; `show <id>` prints how to install it
```

Models go in `~/CatBox/tools/<name>/` and never into Git.

#### Tests

```bash
cd templates/media/media && npm install && npm test        # creator and live (offline, never touches real data)
cd templates/vibecut && npm install && npm test            # editor
```

Third-party notices: `templates/vibecut/THIRD_PARTY_NOTICES.md`. License: MIT.

[简体中文](INSTALL.zh.md) · [Back to README](README.md)

## SECURITY.md (English half)

### Security

Please report security problems privately: open the **Security** tab of this repository and choose **Report a vulnerability**. Don't open a public issue for them. Only the latest version gets fixes.

CupCat's studio service listens only on `127.0.0.1`. Platform sign-ins (Douyin, Bilibili, YouTube and others) stay in CatBox's shared sign-in storage on your computer; keys stay in `runtime/` and are never exported. Live chat and comments are outside text: an agent reading them can be misled, so keep "ask before each step" on if that worries you.

When you run CupCat inside CatBox, CatBox's own [security notes](https://github.com/guigulaoshi/catbox/blob/main/SECURITY.md) apply too: installing a template means trusting its code, and agents act without asking unless you switch that on.

## templates/vibecut/README.md

### VibeCut Video Editor

A local video editing and teleprompter recording app built for CLI agents (Antigravity, Claude Code, Codex, and more). Powered by OpenTimelineIO (`.otio`) project files with zero third-party npm dependencies (requires Node.js 22.13+, `ffmpeg`, and Chrome or Edge to draw subtitles on export). Works both inside CatBox and standalone in any agent app.

#### Layout

- `server.mjs`: Standalone editor server (`--dir <project-dir> --port 4370`, or `--multi --port 4372` under CatBox), serving the timeline UI, mobile preview (`/film`), and teleprompter recorder (`/recorder`).
- `engine/`: OTIO project model, editing operations, subtitle/pacing/export pipeline, browser timeline UI (`engine/web/`), and CLI entry (`engine/tools/cli.mjs`).
- `src/voice-recorder.mjs`: Local teleprompter recording server.
- `compat/`: `open-ui.mjs` and dependency checks for running in other agent desktop apps.
- `features/`: Feature readiness checklist (`node features/check.mjs`).

#### Run & Test

```bash
node server.mjs --dir <project-dir> --port 4370   # start standalone editor
npm test                                          # run tests
```

See [SKILL.md](SKILL.md) and [engine/AGENT.md](engine/AGENT.md) for agent workflows and editing details. License: MIT ([LICENSE](LICENSE)). [中文](README.zh.md)

## Notes from the Chinese skill files (paraphrased in English)

### templates/media/media/README.md and templates/media/skills/media-dev/SKILL.md

- CupCat is described as a local tool for one person streaming to several platforms from one Mac; nothing goes through a cloud. The main service is on port 4319 and the terminal service on 4359.
- Each platform's live method is set to off, virtual camera or stream key. Douyin and WeChat Channels default to virtual camera; the others default to stream key.
- Virtual camera: OBS's virtual camera feeds the platform's own streaming companion app, which does the pushing; CupCat only reads the comments.
- Stream key: the streamer copies the key from the platform and pastes it in; CupCat relays the stream (through mediamtx). The app does not fetch keys automatically, and the agent neither fetches keys nor presses "go live" for the streamer.
- Bilibili gives a new key each stream, after you pick a category and click start. Xiaohongshu needs a 6-digit code from the phone app each time. YouTube's key usually stays the same.
- TikTok: streaming from a computer needs an eligible account to get a key; gifts are not read; comments cannot be read when not logged in.
- Live-room reading uses only what the page already shows: no signed APIs, no packet capture, no third-party key extraction.
- Do not restart the CatBox app or the service while live.
- The LAN entrance (port 4322) is off by default.
- Media data is in a SQLite database, media.sqlite3, included in CatBox's hourly snapshots. Keys are left out of Git, exports and snapshots.

### templates/media/skills/publish/SKILL.md

- The user makes the final click on every platform (「最后一下由用户点，所有平台都是。」). The agent uploads, fills in the form, reads it back, and stops before the publish or schedule button. Login, QR codes and captchas are left to the user.
- Publishing is done in the user's everyday Chrome, in the foreground, with real mouse and keyboard control. No scripts are injected into pages; the stated reason is to stop platforms judging the account as automated and throttling it. The user should not use the computer meanwhile.
- One work is posted once per platform; the platform's list of works is checked before upload.
- Only a file made by the editor's `deliver` command is uploaded, after `verify` confirms that it matches the current project.
- The skill has platform notes for Douyin, WeChat Channels, Xiaohongshu, Bilibili, Weibo, YouTube, X, TikTok and Instagram.
- Schedule windows: Douyin 2 hours to 14 days ahead; Xiaohongshu 1 hour to 14 days; Bilibili 5 minutes to 15 days. Xiaohongshu and Bilibili use Beijing time.
- Douyin, Xiaohongshu and Bilibili scheduled posts can have their time changed without uploading again.
- A scheduled TikTok post cannot be rescheduled: upload again, then delete the old scheduled post. WeChat Channels needs the video uploaded again to change the time.
- The skill says that re-uploading the same content to TikTok lowers the account's reach.

### templates/media/skills/crawl/SKILL.md

- Read-only: no replying, deleting, reporting or blocking. It runs only when the user asks, never on a schedule. Private messages and notifications are not read.
- A failed read is not recorded as 0; the last value is kept and the gap is marked.

### templates/vibecut/SKILL.md

- The project file is `project/剪辑.otio`. The agent edits it through a command-line tool; the user edits the same file on the Edit page. The page is locked while an agent command is running.
- Source footage is read-only. Cuts are timeline operations; noise removal and similar are stored as versions of the source.
- The teleprompter never scrolls by itself; it is moved by hand. The phone page is a 720p preview plus audio-only recording.
- Default loudness, when the user's own rules give none: about −14 LUFS-I, true peak no higher than −1 dBTP.
- Agreement to a cut is not permission to publish; permission comes only from the current chat.

### templates/live/skills/live-clips/SKILL.md

- Turns a stream recording into talking-head clip candidates. It transcribes with local whisper, captures the on-screen topic every 10 seconds, reads it with macOS text recognition, and splits the stream by topic.
- A candidate needs one complete point, about 250 Chinese characters of useful speech (about one minute), and recording coverage of at least 90%.
- A two-hour stream takes about seven or eight minutes to process, mostly transcription.
- It uses only what the streamer really said. The user picks one and the edit chat makes the cut.

### skills/video-writing/SKILL.md

- Reviews a script (first two sentences, evidence, suspense, order, facts) and proposes a new order. It does not write the whole script.
