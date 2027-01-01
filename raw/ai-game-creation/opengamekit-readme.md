# selimagirel/OpenGameKit — README snapshot

> Source: https://github.com/selimagirel/OpenGameKit (README.md, THIRD_PARTY_NOTICES.md)
> Collected: 2027-01-01
> Published: repository created 2026-12-25; last push 2026-12-26

> **Note:** MIT README, snapshotted with screenshots, badges and the author link removed. GitHub metadata at collection: 69 stars, MIT. THIRD_PARTY_NOTICES.md says the supplied reference sheets for Onyx, Sky and Ruby are © Selim.py and marked redistributable: false, while the procedural characters (ashen-knight, dusk-ranger, ember-wraith, fox, cat) are MIT; OpenFX bundles the PixelFX rig math reference (MIT © Patch and Hugo Duprez).

# OpenGameKit

**Describe your game. Generate its assets.**  
Open-source game development tools for humans and AI agents.

**223 verified presets · 4 deterministic studios · 15 shared palettes · 7 AI agent skills · Zero cloud API keys**

[Getting Started](#quick-start) · [Usage Guide](docs/GUIDE.md) · [Use with AI Agents](#use-with-ai-agents) · [CLI & SDK](#command-line-interface-ogk) · [Architecture Audit](docs/ARCHITECTURE_AUDIT.md)

---

## One Toolkit, Four Standalone Engines

OpenGameKit unifies four local-first pixel-art and retro audio tools behind one minimalist discovery workbench, TypeScript SDK, developer CLI (`ogk`), and installable `SKILL.md` agent suite — while keeping every original studio independently usable:

| Studio | Assets | Capabilities |
| --- | ---: | --- |
| **OpenFX** | **133** | Attack & Astral pixel animations (rehearsed on **Onyx**), 27 Armory blades & firearms, 43 HUD/UI widgets, 7 nine-slice panel packs, and 36 `320×180` game screens |
| **OpenSFX** | **72** | 4-voice 48 kHz 16-bit PCM retro synthesizer (2 pulse, triangle, clocked LFSR noise) with deterministic seeded variation banks |
| **OpenTile** | **13** | 47-mask auto-tiling terrain (including strict two-color **One-Bit Crypt**), 5-pass silhouette-locked variations, and 5 route-solved level generators |
| **OpenSprite** | **5** | **Onyx**, **Sky**, **Ruby**, **Fox**, and **Cat** rigged 2D characters & quadrupeds with animated `weapon-grip` and `weapon-tip` attachment sockets |

---

## Three Primary Actions on Every Asset

Every asset in the workbench and registry exposes three immediate workflows:

| Action | Purpose |
| --- | --- |
| **Customize** | Opens the original studio editor (`OpenFX`, `OpenSFX`, `OpenSprite`, or `OpenTile`) pre-selected to that exact asset, palette, and seed. |
| **Download** | Exports game-ready transparent PNG sprite sheets, `atlas.json` frame & socket metadata, 48 kHz `.wav` audio, Tiled `.tmj` / Godot 4 `.tres` resources, and `AGENT_PROMPT.md` as a ZIP. |
| **Use with Agent** | Copies a contextual natural-language prompt paired with reproducible `ogk` CLI commands for AI coding agents. |

Example **Use with Agent** prompt generated for **Samurai Slash** (`openfx:attack/samurai-slash`):

> Add this OpenFX Samurai Slash effect to my existing player attack. Match my character's pixel scale and current color palette (Duskward). Attach the trail to the sword tip (`weapon-tip` socket), synchronize it with the attack animation, generate a matching OpenSFX moonblade sound (`opensfx:combat/moonblade`), and preserve my existing combat logic. Test the result in-game.

---

## Quick Start

Requires **Node.js 22.12+** (tested on Node 26). No external package installation, account, or API key is needed.

```sh
git clone https://github.com/selimagirel/OpenGameKit.git
cd OpenGameKit

# 1. Verify runtime, all 223 assets, 15 GameStyles, and 7 Agent Skills
node bin/ogk.mjs doctor

# 2. Start the local workbench & all four studio editors on http://127.0.0.1:4173
node bin/ogk.mjs serve --port 4173

# 3. Run automated determinism, registry, contrast & export tests
npm test
```

Open **`http://127.0.0.1:4173/`** in your browser:
- **OpenGameKit Workbench:** `http://127.0.0.1:4173/`
- **Standalone Studios:** `/editors/openfx/`, `/editors/opensfx/`, `/editors/opensprite/`, `/editors/opentile/`

---

## Use with AI Agents

Install all 7 `SKILL.md` packages (`opengamekit`, `opengamekit-fx`, `opengamekit-sfx`, `opengamekit-tiles`, `opengamekit-sprites`, `opengamekit-ui`, `opengamekit-integrate`) into your preferred AI coding agent:

```sh
# Workspace (.agents/skills)
node bin/ogk.mjs skills install --target agents

# OpenAI Codex (~/.codex/skills)
node bin/ogk.mjs skills install --target codex

# Claude Code (~/.claude/skills)
node bin/ogk.mjs skills install --target claude

# Cursor (.cursor/skills)
node bin/ogk.mjs skills install --target cursor
```

### Optional Local MCP Server (`stdio`)

Add OpenGameKit's workspace-confined MCP server (`search_assets`, `inspect_asset`, `list_styles`, `analyze_project`, `generate_asset`, `generate_variations`, `compose_event`, `validate_assets`) to your MCP client config:

```json
{
  "mcpServers": {
    "opengamekit": {
      "command": "node",
      "args": ["/absolute/path/to/OpenGameKit/packages/mcp/src/index.ts"]
    }
  }
}
```

---

## Command-Line Interface (`ogk`)

```sh
# Discover & inspect verified presets
node bin/ogk.mjs search "samurai slash"
node bin/ogk.mjs list --category world --json
node bin/ogk.mjs inspect openfx:attack/samurai-slash --style duskward --engine godot

# Generate effects, 1-bit worlds, rigged sprites & 48 kHz WAV variation banks
node bin/ogk.mjs generate openfx:attack/samurai-slash --style duskward --frames 16 --fps 24 --engine godot --output ./assets/fx
node bin/ogk.mjs generate opentile:terrain/one-bit-crypt --engine godot --output ./assets/world
node bin/ogk.mjs generate opensprite:character/onyx --clips idle,walk,attack --frames 8 --output ./assets/characters
node bin/ogk.mjs variations opensfx:movement/stone-step --count 6 --pitch-range 0.08 --seed 42 --output ./assets/audio

# Compose synchronized combat events & validate exported PNG/WAV/JSON files
node bin/ogk.mjs compose player-sword-attack --style dark-fantasy --engine godot --output ./assets/events/sword
node bin/ogk.mjs build ./gamekit.json
node bin/ogk.mjs validate ./examples/ashen-keep/assets
```

### TypeScript SDK (`@opengamekit/core`)

```ts
import { createGameKit } from './packages/core/src/index.ts';

const kit = await createGameKit({ style: 'duskward', seed: 8421, engine: 'godot' });
const slash = await kit.fx.generate({ preset: 'samurai-slash', frames: 16, direction: 'right' });
const swing = await kit.sfx.generate({ preset: 'moonblade' });

await kit.export({
  assets: [slash, swing],
  engine: 'godot',
  output: './assets/generated'
});
```

See the complete step-by-step **[User & Agent Guide](docs/GUIDE.md)** for customization workflows, palette styles, and Godot / Phaser / Canvas / Unity integration recipes.

---

## License & Provenance

OpenGameKit software and procedural engines (`OpenFX`, `OpenSFX`, `OpenTile`, `OpenSprite`) are released under the [MIT License](LICENSE). Software and supplied character artwork rights (`Onyx`, `Sky`, `Ruby` © Selim.py) are kept strictly separate — see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
