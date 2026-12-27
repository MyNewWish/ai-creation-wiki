# 0x0funky/agent-sprite-forge — README snapshot

> Source: https://github.com/0x0funky/agent-sprite-forge
> Collected: 2026-12-27
> Published: repository created 2026-04-23; last push 2026-12-27 (README at that commit)

> **Note:** MIT-licensed README snapshot. Images, the star-history chart, the browser-version survey and the commercial-services lines were dropped. GitHub metadata at collection: 8771 stars, MIT.

# Agent Sprite Forge

Languages: [English](./README.md) | [繁體中文](./README.zh-TW.md) | [简体中文](./README.zh-CN.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md)

<p align="center">
</p>

<p align="center">
</p>

<p align="center">
  <strong>Agent skills that turn a request into 2D game art: characters, moves, maps, and whole games you can play in the browser.</strong>
  <br />
  For Claude Code, Codex, Grok and Antigravity. <a href="#one-ai-subscription-is-enough">One AI subscription is enough</a>, and you need no API key.
</p>

<p align="center">
  <a href="#one-ai-subscription-is-enough">Which AI?</a> ·
  <a href="#quickstart">Quickstart</a> ·
  <a href="#what-it-makes">What it makes</a> ·
  <a href="#what-to-say">Prompts</a> ·
  <a href="#games-made-with-it">Games</a> ·
  <a href="#all-pages">All pages</a> ·
  <a href="./CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <br />
  <br />
  ▶ Films: <a href="https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.1.0">what is new in v1.1 (75 s)</a> · <a href="https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.1.2">what each AI can do (66 s)</a> · <a href="https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.0.0">the three games above (1:43)</a>
</p>

<p align="center">
  <br />
</p>

## One AI subscription is enough

Codex, Grok or Antigravity can each do it alone. Claude Code directs very well but cannot paint, so it needs one of them beside it.

Here four set-ups got the same finished sprite and the same request, a flying side kick. All they had to go by was ASF's guides:

<p align="center">
</p>

| You have | Who does what | This kick and a run took |
|---|---|---|
| **Codex** | It directs and paints. | 6 pictures, 13 minutes |
| **Grok** | It directs, and its video model moves her. | 3 clips, 22 minutes |
| **Claude Code + Codex** | Claude directs, Codex paints. | 12 pictures, 101 minutes |
| **Claude Code + Codex + Grok**<br />our pick | A Grok clip shows the movement, Codex paints every drawing, Claude directs and checks. | 13 pictures and 2 clips, 65 minutes |
| **Antigravity** | It directs and paints. We tried it on [another figure](./docs/which-ai.md#the-same-robot). | 2 pictures, 23 minutes; then its picture allowance ran out |

One sentence is enough as well. Each of these two otters, sprite and blow, was made by one AI alone from *"A stout otter lumberjack in a checked shirt with a big axe, true pixel art for a side-view action game: standing and breathing, and one heavy blow with the axe."*

<p align="center">
  <br />
  <sub>Codex: 5 pictures, 13 minutes. Grok: 6 pictures and a clip, 30 minutes.</sub>
</p>

<sub>One run each, so this shows what each set-up can do and is no ranking. The stage, the posts and logs, the light, the blow effects and the slow motion were added by us.</sub>

**To get our pick**, sign in to the Codex and Grok CLIs on the same computer and say this in Claude Code:

```text
Use $video2dsprite and $generate2dsprite on my finished sprite hero.png: [the move, from the
wind-up to the way back to standing]. Take the movement from a Grok clip, then have Codex paint
every drawing clean on the sprite's own dots. Show me the frames you chose before you paint.
```

[What each AI can and cannot do, how our pick works, and every run with its weak spots →](./docs/which-ai.md)

## Quickstart

**1. Install.** In Claude Code, as a plugin:

```bash
claude plugin marketplace add 0x0funky/agent-sprite-forge --sparse .claude-plugin skills
claude plugin install agent-sprite-forge@agent-sprite-forge
python -m pip install "numpy>=1.26" "Pillow>=10.1" "scipy>=1.11"
```

In Codex, Grok or Antigravity:

```bash
git clone https://github.com/0x0funky/agent-sprite-forge.git
cd agent-sprite-forge
python -m pip install -r requirements.txt
python tools/install_skills.py --apply --host codex    # Grok: --host grok   Antigravity: --host agents
```

**2. Open a new session** and say what you want. The agent paints with the Codex, Antigravity or Grok CLI you are signed in to; [API keys](./docs/routes-and-keys.md#setting-api-keys) are optional.

**3. Only for some things:** clips need [ffmpeg](https://ffmpeg.org/) 5.1 or newer; HD-2D battles and side-scrollers need [Blender](https://www.blender.org/download/) 4.2 or newer (free). [All requirements](./docs/tools.md#requirements)

<a id="new-in-v11-moves-from-words-things-that-turn-eight-directions"></a>

## What it makes

<table>
  <tr>
    <td align="center" width="50%">
      <br />
      <strong><a href="./docs/moves-things-directions.md#how-a-move-is-painted">Moves from words</a></strong>
      <br />
      <sub>Say what happens; the image model designs the key drawings and what lies between them. No video clip, no skeleton.</sub>
    </td>
    <td align="center" width="50%">
      <br />
      <strong><a href="./docs/moves-things-directions.md#how-a-thing-is-made">Things that turn, take light and break</a></strong>
      <br />
      <sub>One painting becomes 32 sides and a heap of pieces.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <br />
      <strong><a href="./docs/moves-things-directions.md">Eight directions</a></strong>
      <br />
      <sub>Small figures for maps seen from above, standing and walking.</sub>
    </td>
    <td align="center" width="50%">
      <br />
      <strong><a href="./docs/playable-games.md">Living maps and playable games</a></strong>
      <br />
      <sub>HD-2D battles, side-scrollers with real depth, maps with wind, water and lamps. Each is one HTML file.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <br />
      <strong><a href="./docs/sprite-sets.md">A whole set from one still</a></strong>
      <br />
      <sub>You approve one picture; idle, walk, run, attack, jump and hurt follow, one clip each. HD or pixel.</sub>
    </td>
    <td align="center" width="50%">
      <br />
      <strong><a href="./docs/pixel-styles.md">Real pixels from AI pictures</a></strong>
      <br />
      <sub>True 1x sprites on one grid, in the look of a picture you like.</sub>
    </td>
  </tr>
</table>

Also: [maps](./docs/maps.md) with collision for Tiled, Godot 4 and LDtk, and icons, props and effects.

## What to say

Fill in the brackets with your own world; the agent asks for what is missing.

```text
Use $generate2dsprite to make a master still of [who] for a 2D [kind of game], side view, facing
right. Show me three takes. Then use $video2dsprite to turn the one I approve into idle, run,
attack and hurt, and export it for Godot.
```

```text
Use $generate2dsprite on my finished sprite hero.png and let the image model design an attack
from key drawings, no video clip: [what happens, from the wind-up to the way back to standing,
and what each hand does]. Show me the six key drawings before you go on.
```

```text
Use $generate2dsprite to make [two or three things] that turn, take light and break, in the
manner of style.png, as my game sees them from above at a slant.
```

```text
Use $generate2dmap to make a living map from above that I can walk through in the browser: [a
place], [when], made of [two or three materials]. Only there one finds [three things].
```

```text
Use $generate2dmap to make an HD-2D boss battle I can play in the browser: [who] against [what],
in [where and when]. [Which parts of it] can break off, and then it fights in another way. First
show me four manners to choose from.
```

[More prompts →](./docs/prompts.md)

## How it works

1. **You say what you want.** The agent asks for what is missing and plans size, view and motion.
2. **An AI draws it**, the one you already have. You approve the first picture before anything is built on it.
3. **Tools measure and mend**: background, pixel grid, size, colours, timing, feet that must not slide. Only the bad drawing is painted again.
4. **You get files for your engine**: PNG frames and sheets with timing, Aseprite, Godot 4, WebM and MP4 for the web, Tiled and LDtk for maps, one HTML file for a playable page.

Three things to know. Look at hands and faces yourself: the tools cannot judge them. Playable pages are web pages, not engine projects, and were tried in Chrome and Edge on one Windows PC. And what is proven, and what is not, stands in the [known limitations](./docs/known-limitations.md).

## Games made with it

The three at the top are ours: an HD-2D boss battle, a side-scroller on a rainy harbour street, and a living map with a small story ([how they were made](./docs/playable-games.md)). Yours will not look like them, because ASF has [no look of its own](./docs/playable-games.md#your-world-not-ours).

<p align="center">
  <br />
  <a href="./docs/showcase.md">Earlier games and pieces →</a>
</p>

## All pages

| Page | What is in it |
|---|---|
| [Which AI do you have?](./docs/which-ai.md) | Every comparison, with numbers and weak spots |
| [Moves from words, things that turn, eight directions](./docs/moves-things-directions.md) | New in v1.1 |
| [From one hero to a playable game](./docs/playable-games.md) | New in v1.0: HD-2D battles, side-scrollers, living maps |
| [Pixel styles](./docs/pixel-styles.md) | Real pixels (v0.7), pixel looks (v0.6), hibit and its effects (v0.5) |
| [One still, a whole set of actions](./docs/sprite-sets.md) | The way by clips (v0.4), step by step, and engine exports |
| [Maps](./docs/maps.md) | Kinds of maps, checks, exports |
| [Routes, providers and API keys](./docs/routes-and-keys.md) | Which image and video models are used, in which order; keys; spending |
| [Install, skills, tools, requirements](./docs/tools.md) | Everything that is in the box |
| [Suggested prompts](./docs/prompts.md) | To copy |
| [Games and pieces from earlier releases](./docs/showcase.md) | Prototypes, effect sheets, art drawn by code |
| [Live tests](./docs/validation-2026-12-27.md), [older ones](./docs/validation-2026-10-06.md), [known limitations](./docs/known-limitations.md) | What was tried and what was not |

## License and credits

**License:** MIT, see [LICENSE](./LICENSE). It covers this repository's code and documentation, not what you generate with it: pictures and videos from an AI model are subject to that provider's terms. Do not trace or prompt for characters or people you do not own.

**Third parties:** the optional pixel effects route runs [pixelfx](https://github.com/patch-gg/pixelfx) by Patch, a separate MIT project that you clone yourself; it is not bundled here. Every render writes a `CREDITS.txt`: keep it with the frames and credit pixelfx in your game. pixelfx in turn credits Sprite Fusion's pixel-art VFX by Hugo Duprez (MIT) and Hollow Crown by rehan-remade (MIT). The effects in our hibit pictures are credited in [CREDITS-pixelfx.txt](./src/hibit/CREDITS-pixelfx.txt). All details: [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).
