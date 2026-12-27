# NVAI-open README (excerpt)

> Source: https://github.com/Mantux775/NVAI-open
> Collected: 2026-12-27
> Published: Unknown (repository created 2026-10-19; README at v1.12.4)

> **Note:** Excerpt of the README under the MIT licence (Copyright (c) 2026 Mantas Rötschke): the opening, the agent, graphics-card, Mac, requirements, licences, 3D and remote-GPU sections, verbatim, with images removed. The full README is about 133 KB and bilingual, so it is not snapshotted whole. Repository metadata at collection: 102 stars, 23 forks, language Swift, last push 2026-12-27. GitHub description: "Studio for whole videos and asset generation on your own PC or Mac: images, video with sound, voice, music and 3D models, all local. Free (MIT license) and uncensored."

Privacy first: a studio for films, images, voices, music and 3D modelsthat runs on your own computer.
What you make stays with you: no cloud, no subscription, no credits. Your own graphics card does the work. The interface feels familiar, like a video editor you already know: media on the left, preview in the middle, timeline below. Your characters stay recognizable from scene to scene, and you always see how long a step takes. If you like, Claude Code or another AI agent does the clicking for you.
I vibe-coded it for my own projects, now it's yours too: free and open source (MIT), for NVIDIA, AMD Radeon, Intel Arc and Mac.
A 15-minute film costs about €4 of electricity here, and about $100 to $800 with the big online services: What would it cost with others?
Download · Tutorials&nbsp; · What it does · What's new · Tips · Docs · Videos · Deutsch
**Version 1.12.4 is here, for Windows and Mac:** write one sentence about your idea, and the assistant fills in the scenes and writes out what moves in them. New: give somebody another sweater in a finished clip, and the room, the camera and the face stay as they were ([release notes](https://github.com/Mantux775/NVAI-open/releases/tag/v1.12.4)).

### Remote GPU


Your own computer does the work, and that stays the default. But sometimes a project grows bigger than your graphics card. Then you rent a strong one for a few hours and finish your film after all. It also helps if your PC has no strong card, and you still keep full control: you choose the provider, the card and the models, and you work in the same Studio as always.

**Why it is still private:** there is no NVAI-open cloud in between, and nothing goes to me. Your PC talks through an encrypted connection to a server that you rented yourself. The app, your projects and all results stay on your PC; the server only gets what a job needs, and after the job it is deleted there. What remains is the provider: whoever runs the machine could technically look inside. So the app tells you what to check before you rent.

**What it costs:** I tested it with an RTX 4080 SUPER for €0.64 per hour; 5 seconds of 1080p video with sound took 108 seconds there. NVAI-open shows the costs and reminds you when nothing computes there; at Trooper.AI you start and stop the server with one click. No provider sponsors this.

[Tutorial with video](docs/tutorials/remote-gpu.md) · every detail with screenshots: [docs/REMOTE_GPU.md](docs/REMOTE_GPU.md)

### 3D: from an image to a model

Generate an image of an object and turn it into a GLB model. TripoSG, which the setup brings along, builds the shape. TRELLIS.2 paints the textures too, but needs an installation from source ([details](docs/INSTALL.md#optional-3d-workers)).

### Claude Code and other AI agents: your assets on request

[Tutorial with video](docs/tutorials/agent.md): an agent builds a small film from one sentence.

NVAI-open comes with an MCP server at `http://127.0.0.1:8100/mcp`. While NVAI-open is running, register it once in Claude Code:

```
claude mcp add --scope user --transport http nvai http://127.0.0.1:8100/mcp
```

WorkBuddy, Cursor and other agents that take an address get the same one in their `mcp.json`:

```json
{"mcpServers": {"nvai": {"type": "http", "url": "http://127.0.0.1:8100/mcp"}}}
```

Then just ask your agent: "Make a weathered wooden barrel as a 3D model and put it into Assets/Generated/Meshes". Claude, for example, picks a model, asks before a download, generates, and copies the result into your project. "Models → AI agents (MCP)" in the app shows your address with entries to copy. Setup and all tools: [docs/CLAUDE_CODE.md](docs/CLAUDE_CODE.md)

Good to know: NVAI-open computes everything on your PC, but Claude Code itself runs at Anthropic. Your messages and the pictures it looks at go there. If you want that part to stay at home as well, an AI on your own computer is possible too: [Strata](https://github.com/Niko1221/Strata), for example, runs Qwen 4 locally and connects it to Claude Code, OpenCode and other agents. It then shares the graphics card with NVAI-open.

### Graphics cards and uncensored models

NVAI-open picks the right model versions for your card: NVFP4 on an RTX 50, INT8 on RTX 20, 30 and 40. With several cards it uses the strongest one or the one you choose, also across makers, and when you put in another card it offers to switch over ([details](docs/CARDS.md#another-card-or-several)). Radeon cards work experimentally: from the RX 6600 up with ROCm, the RX 5000, RX 6500/6400 and older Radeons through Vulkan (on the RX 5000 and RX 6500/6400 ROCm can be chosen instead). Intel Arc cards also run through Vulkan. Which models each card gets, with measurements: [docs/CARDS.md](docs/CARDS.md). Testers are very welcome in [#2](https://github.com/Mantux775/NVAI-open/issues/2). Details: [docs/INSTALL.md](docs/INSTALL.md)

NVAI-open has no content filter of its own. The model list marks every model as censored, partly censored or uncensored, and more models and LoRAs from Hugging Face and Civitai are under "Models" → "Search models and LoRAs". Respect the law and each model's license; the FLUX 3 license, for example, requires a review of every image before it is published. Overview: [docs/MODELS.md](docs/MODELS.md#censored-or-uncensored)

### Mac app, PhotoCraft add-on, iOS

- **Mac:** a native app for Apple Silicon. Images with FLUX.2 Klein and Z-Image Turbo (generate, edit, fill, reference images, LoRAs), character cards, restoring old photos, music and sounds with Stable Audio 3, a narrator voice with Qwen3-TTS, short videos with LTX-Video (bigger video models from 16 GB of memory, with sound from 32 GB), the Studio with its assistant, and audio forensics with review packages. When your Mac is too small for the big models, it can compute with FLUX 3, LTX-2.5 and LongCat on a [rented server](docs/REMOTE_GPU.md#on-the-mac). It guides you the same way as on Windows, with the step bar, the time on every button and the job list. On a Mac mini M1 with 8 GB, 30 seconds of music take about 13 seconds and 2 seconds of video about 95 seconds.
- **[PhotoCraft](https://github.com/storytold/photocraft) add-on:** select an area in this great open-source photo editor, fill it, rework it or restore it, and the result comes back as a layer. Tested with PhotoCraft 0.23.1. Thanks to the PhotoCraft developers for such a well-scriptable editor.
- **iOS (closed beta):** a 3D scanner that turns photos of real objects into models. Tell me in an issue if you would use it.

### Requirements

| | Windows | macOS |
|---|---|---|
| System | Windows 10 (2004+) or 11, 64-bit | macOS 15 or newer, Apple Silicon |
| Graphics / memory | 12 GB+ VRAM recommended (8 GB works with the INT8 models, 4 GB with the GGUF models through Vulkan). NVIDIA: driver 580.88+. AMD Radeon RX 7000/9000 (RX 5000 and RX 6000 experimental): driver 26.2.2+; older Radeons and Intel cards through Vulkan (experimental) | 16 GB RAM or more recommended (8 GB works for images and short videos; for the big models a rented server) |
| Disk | about 10 GB for the program, plus 5 to 40 GB per model | about 1 GB for the app, plus about 10 GB for FLUX.2 Klein |
| Internet | for setup (about 3 GB) and model downloads | for model downloads |

### Licenses

The code is under the [MIT License](LICENSE): do whatever you want with it. Third-party components keep their own licenses, see [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt); ComfyUI (GPL-3.0) is shipped as a separate program with its full source. Models are not part of this repository; each has its own license, shown in the model list, together with the parts it loads from other makers (text encoder, VAE) where their license differs.


</p>
Lettering gets lost on the way to the mesh. "Take the front from the image" puts the source image onto the front of the model:

From the features table: LTX-2.5 makes picture, speech and sounds in one go, in 1080p. MiniMax H3 and Wan 2.2 are there too.
