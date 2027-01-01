# shinyobjectz/raea (Render Anything Engine) — README excerpt, plus a WeChat review

> Source: https://github.com/shinyobjectz/raea (README.md, LICENSE); WeChat review https://mp.weixin.qq.com/s/i7MIC3ptgDvZgbhr0cYqpw (未晚x先生, 2027-01-01)
> Collected: 2027-01-01
> Published: repository created 2026-10-18; last push 2026-12-31; README describes 0.3

> **Note:** Licence is FSL-1.1-ALv2 (Functional Source License, Apache 2.0 future licence), not a permissive open-source licence, so this is an excerpt. GitHub metadata at collection: 10188 stars, licence NOASSERTION. The WeChat reviewer read the repo, README and LICENSE but did not install or run raea; its speed figures are the vendor's own. The review is the author's copyright and is not reproduced.

## Facts the wiki cites (README)

- Render Anything makes videos, ads, motion graphics and games on your own computer; your AI agent does the editing and you say what to change. The engine and command are called raea. Free, no account. Agents such as Claude Code and Codex learn it from the bundled skill. Example request from the README: "Cut these clips into a 15-second ad with captions. Try three openings, in 9:16 and 1:1."
- The README banner: 180 frames in 0.8 seconds, from one file of code.
- Install: Mac (Apple silicon) and Linux (x86_64) `curl -fsSL https://raea.io/install | sh`; Windows 10 and 11 `irm https://raea.io/install.ps1 | iex`. Linux uses system FFmpeg: `sudo apt install ffmpeg libasound2t64 libpipewire-0.3-0`.
- `raea serve` opens work in the browser: cut by the words (it hears who says what; the agent picks lines, not timecodes, and captions follow); one cut, every version (openings, offers, lengths and sizes share it); comment on the picture; see what works (what the best posts in your field share).
- Campaign reuse: it makes each part once and reuses it, drawing 2,062 of a campaign's 12,084 frames; measured with each tool's own render command on an M5 Pro; the benchmark page says where it won't help.
- A film is code: scenes mix text, footage, sound and 3D using Solid and Three.js. Commands: `raea render flight.tsx flight.mp4 --in rays=on`; `raea page flight.tsx site` builds a website; `raea play game.tsx` plays a game in a window; `raea render scene.tsx ad.mp4 --all` renders every version and size; single frames with `--at 0:00`.
- Video export runs on the GPU without a browser; on Macs and on Linux with Intel graphics video stays on the GPU end to end; other systems use FFmpeg, which is slower. Optional ray tracing written in Slang; try a single frame first.
- MCP: `claude mcp add raea -- raea mcp` (Claude Code), `codex mcp add raea -- raea mcp` (Codex). In a product, scenes can read text, prices and sizes from a table; approving, sharing and sending stay with a person.
- 0.3 is rewritten from scratch: Mac download 70 MB instead of 328; a 10-second ad takes 2.1 seconds instead of 5.3. It can't run 0.2 or earlier React projects. Only in 0.2: the desktop app, moving 3D parts by hand, the drag-and-drop timeline, Bevy plugins and Blender, playable ad exports, searching folders and Apple Photos by picture. Roll back with RAEA_VERSION=0.2.0.
- Licence: FSL-1.1-ALv2 — use it for anything but a competing product; each version becomes Apache 2.0 after two years.

## Facts the wiki cites (WeChat review)

- On 2027-01-01 the repo had 9701 stars, 693 forks and 2595 commits; an earlier snapshot on December 31 was about 9000 stars, adding 1500 in a day.
- Vendor benchmark: 12 ads in 36.5 seconds against 12 分 08 秒 for Remotion, on an M5 Pro.
- Some third-party articles describe it as Rust and Bevy underneath; the current README doesn't emphasise that.
- Advice: don't pipe the install script straight into a shell — download it, read what it downloads, where it writes and whether it needs admin rights, then install. Verify the repo and LICENSE first.
- Third-party reports and older READMEs say it is still unstable, especially on Linux and Windows; 0.3 is a fresh rewrite; try small scenes before real projects.
- GitHub's licence detection shows Other/NOASSERTION; the LICENSE file is authoritative.
