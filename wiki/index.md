# Knowledge Base Index

## ai-3d-and-motion

AI tools for 3D assets and character motion: image-to-3D, Blender automation, motion generation and retargeting.

| Article | Summary | Updated |
|---------|---------|---------|
| [3D Model Anything (Wes Bos)](ai-3d-and-motion/3d-model-anything.md) | LiDAR iPhone app + `scan-to-threejs` agent skill: scan a room, agent rebuilds an editable Three.js scene checked against posed photos; MIT code, five browser views | 2026-12-14 |
| [3AGameFactory-Motion (OpenDCAI)](ai-3d-and-motion/3agamefactory-motion.md) | PKU agentic framework: one sentence to rigging + controlled motion for six body types; DivDynBench; LLM motion programs beat motion models and video recovery; framework 50.72 vs Claude alone 47.03; game-route advice and GLB acceptance checks | 2026-12-21 |
| [AI 3D and motion tools compared](ai-3d-and-motion/ai-3d-and-motion-tools-compared.md) | Twenty-three 3D/motion tools side by side (incl. blender-anything, the Bob single-binary engine, 2D line-art SVG animation, the Sculta modeling engine, the sand3d Python modelling library, Microsoft TRELLIS.2 image-to-PBR-3D, Google GNM head model, Code Any Shape image-to-Blender-code, Papercraft pop-up paper worlds, Scenario for Blender, teardown simulators, 3D Model Anything room scans and LiteReality-Agent real-to-sim): what they make, form, hardware, licences | 2026-12-22 |
| [Astra 3D Studio and a 20-repo 3D studio stack](ai-3d-and-motion/astra-3d-studio-and-20-tool-stack.md) | WeChat list of 20 repos for an agent-built 3D studio (three.js, Blender + MCP, MPFB2, Poly Haven, glTF-Transform, Unreal + MCP, Playwright, SwiftShader, FFmpeg) around 0xCodez's Astra 3D Studio: one-sentence brief → Three.js/Blender/Unreal scene, deterministic `?t=` frames, final/clay/wire passes; no LICENSE file; not all 20 are open source | 2026-12-19 |
| [AssetFurnace (image-to-3dlab)](ai-3d-and-motion/assetfurnace.md) | Local studio: sentence or picture to rigged, animated GLB on Apple Silicon or NVIDIA | 2026-12-10 |
| [Codex + Blender MCP ghost ship](ai-3d-and-motion/codex-blender-mcp-ghost-ship.md) | Case study: a designer drives Blender with Codex to turn a poster into a 7-second animation; four fixes (model not texture, ship made of sea, sword summons the ship, scripted seam check of 239,064 samples); published prompt; ~56 MB editable project | 2026-12-22 |
| [blender-anything (TiElixir)](ai-3d-and-motion/blender-anything.md) | MIT Claude Code skill: phone video plus one known size (or robot-vacuum map, LiDAR) → solved cameras, measured editable Blender room, fitted exposure and colour, evidence list of measured vs guessed; ~1 cm on synthetic samples, an hour or more per room; bad at trees, water, glass | 2026-12-22 |
| [Blender Skills](ai-3d-and-motion/blender-skills.md) | Director-routed Blender skill pack over Blender MCP, blockout to engine export | 2026-12-10 |
| [Code Any Shape (dyfcalid)](ai-3d-and-motion/code-any-shape.md) | JHU/UIUC/Stanford 4B VLM (Qwen3.5-4B, Apache-2.0): image or mesh → editable GeoFunc script with named constants, built in Blender 5.0.1; CAS-Bench 80.7% success vs 47.5% best closed model; Linux + 16GB GPU locally, HF demo | 2026-12-17 |
| [GNM (Google)](ai-3d-and-motion/gnm.md) | Apache-2.0 (commercial OK) parametric 3D head with eyes, teeth and tongue (253 identity + 383 expression, NumPy/JAX/PyTorch/TF, UDIM) plus GNM Prediction: photos or monocular video → 729 landmarks → fitted head → 68 OpenXR blendshapes; head only (Body on roadmap), gaze channels output 0, Windows needs libllvm-c19 | 2026-12-21 |
| [image-blaster](ai-3d-and-motion/image-blaster.md) | Claude skills turning one image into a splat world, meshes and SFX via World Labs and FAL | 2026-12-10 |
| [img2threejs](ai-3d-and-motion/img2threejs.md) | Reference image to procedural Three.js model (code-only) or textured GLB; eight vision-gated passes (score ≥ 0.7), scripts do the zero-token work; "assets as code" | 2026-12-14 |
| [Humanoit (azakhary)](ai-3d-and-motion/humanoit.md) | MIT open-source browser 3D character editor: MetaHuman-style body/face, Ornatrix-style strand hair, Marvelous-style pattern clothing; GLB/OBJ/CSV export; Companion app with MCP server for AI assistants; most character assets not MIT | 2026-12-21 |
| [Kimodo (NVIDIA)](ai-3d-and-motion/kimodo.md) | Kinematic motion diffusion for human and robot motion, with benchmark and demo | 2026-12-10 |
| [line-art-animation (JDhruv14)](ai-3d-and-motion/line-art-animation.md) | Claude skill + TS library for animated ink line-art SVG: solved walk gaits, springs, day/night palette, deterministic video capture | 2026-12-12 |
| [Motion2MixamoRig](ai-3d-and-motion/motion2mixamorig.md) | Video or photo motion retargeted onto Mixamo-rigged characters; CLI + Blender extension | 2026-12-10 |
| [LiteReality-Agent (Cambridge)](ai-3d-and-motion/litereality-agent.md) | Real-to-sim paper: RGB-D room scan → layout repair → procedural/TRELLIS.2 assets → agent edits `Room.py` against same-pose photos → MuJoCo; beats GPT-6/Fable 5.1 agents on 10 scenes | 2026-12-14 |
| [MotionBricks (NVIDIA)](ai-3d-and-motion/motionbricks.md) | Real-time modular latent motion in-betweening for SOMA humans and G1 robots | 2026-12-10 |
| [Bob (Bndrwe)](ai-3d-and-motion/bob.md) | MIT 1.22 MB single-binary 3D engine written in Rattle: Sculta-Pipe scripts, per-part watertight/near-touch checks for agent self-repair, CPU path tracer, rigs and walk cycles, GLB/STL/3MF, MCP batching; 189x faster than Blender on its own small benchmarks; native Linux x86-64 only | 2026-12-22 |
| [Sculta (wrong-nebula)](ai-3d-and-motion/sculta.md) | GPL pure-Rust headless modeling engine for agents (CLI/WASM/MCP) replacing Blender `bpy`, formerly Forma; declarative Sculta-Pipe, strict booleans, zero-GPU renders; self-reported benchmarks (Pass@3 95.5%, Pass@1 67.2%); GPL with a possible move to MIT/Apache; size and schema figures disputed | 2026-12-14 |
| [TRELLIS.2 (Microsoft)](ai-3d-and-motion/trellis-2.md) | MIT 4B image-to-3D model: O-Voxel sparse voxels keep open, non-manifold and internal geometry; PBR GLB (roughness, metallic, opacity) in ~3 s at 512³ on H100 (~60 s at 1536³); texturing for existing meshes; full training/fine-tuning code; Linux + ≥24GB NVIDIA; nvdiffrast/nvdiffrec licences separate | 2026-12-21 |
| [teardown (elvarofficial)](ai-3d-and-motion/teardown.md) | MIT agent skill: one sentence to an interactive three.js machine teardown simulator in one offline HTML (live gauges, per-part buttons, auto tour, 60fps MP4); teaching tool, not CAD | 2026-12-14 |
| [Papercraft (xikhar)](ai-3d-and-motion/papercraft.md) | MIT agent skill distilled from a three.js pop-up game: builds walkable pop-up paper worlds, pages and MP4s from a brief; twelve numeric material rules (card 1.5-3 % thickness, 100-250 pieces in frame, 8-15 % overshoot hinge motion), JS kit with procedural paper foley and music, deterministic `capture.py` rendering | 2026-12-17 |
| [Scenario for Blender (scenario-labs)](ai-3d-and-motion/scenario-blender-plugin.md) | Experimental GPL Blender 5.0+ extension: Scenario cloud image/video/mesh/PATINA PBR/audio/HDRI generation from scene captures, Blockout greybox from text, JSON Film tasks; local MCP server (127.0.0.1:9876) for Claude Code/Codex/Cursor; needs paid Scenario account and Creative Units | 2026-12-19 |
| [sand3d (Sandflow)](ai-3d-and-motion/sand3d.md) | Apache-2.0 Python library over `bpy`: objects as short programs with named parts and joints (38-line washing machine), GLB/URDF/USDA/IFC/OBJ/STL export; 106,094 models (10,456 articulated); median 4.0× fewer tokens than Blender Python on 30 parts (only 9 bpy baselines correct); six CC BY 4.0 program datasets | 2026-12-22 |
| [SCAIL-2](ai-3d-and-motion/scail-2.md) | End-to-end controlled character animation and replacement in video | 2026-12-10 |

## ai-coding-agents

Coding-agent clients and control planes: tools that run, orchestrate and supervise agents such as Claude Code and Codex.

| Article | Summary | Updated |
|---------|---------|---------|
| [Agent-skill supply-chain attacks (December)](ai-coding-agents/agent-skill-supply-chain-attacks.md) | Secondhand summary: LeaderboardCoup (5,000+ poisoned skills.sh packages, 1.01亿 fake installs, Windows stealer), AI-Hulud config worm, 1,100+ live secrets in public .claude/settings.local.json; read-only checks, four rules, T0–T3 trust tiers | 2026-12-22 |
| [T3 Code](ai-coding-agents/t3code.md) | MIT control plane for local coding agents (Claude Code, Codex, ACP…): one server, desktop/web/phone clients, worktrees, remote | 2026-12-10 |
| [Muse Glimmer 1.5 (Meta)](ai-coding-agents/muse-glimmer-1-5.md) | Apache-2.0 open-weight ~30B multimodal model retrained for coding agents; DeepSWE 4.4%→74.1% (Meta, different settings), AA index 31; 4-bit on 24–32GB GPUs or 32GB Macs; muse-inference engine (`pull glimmer_1_5`, `serve pi|opencode|hermes`), no API key, 1M+ context | 2026-12-21 |
| [OpenBot (CopilotKit)](ai-coding-agents/openbot.md) | Self-hostable AI-coworker workspace: Bots with their own computers, tools and routines; any AG-UI agent (15 framework examples), MCP tools, Cedar policies, approvals, audit, take-over; MIT template but needs separately licensed CopilotKit Intelligence (free locally); example: a three-agent weekly repo-review team | 2026-12-19 |
| [AgentOffice (harishkotra)](ai-coding-agents/agent-office.md) | MIT pixel-art virtual office (Phaser + Colyseus + React): Ollama agents run a ~15 s think loop, talk, assign tasks, run sandboxed JS, search the web and hire new teammates; SQLite + embedding memory, Big Five personalities | 2026-12-22 |
| [Rattle (Anthropic)](ai-coding-agents/rattle.md) | Apache-2.0 research-preview Rust-like dependently typed language: requires/ensures contracts in the AnTT proof assistant, proofs carried from MIR down to x86 bytes; demos: verified compiler, zlib (~1.5× libdeflate), ray tracer; not audited; proofs check rules, not whether rules are complete | 2026-12-19 |

## ai-game-creation

Open-source tools that turn local coding agents (Claude Code, Codex, pi, …) into game developers.

| Article | Summary | Updated |
|---------|---------|---------|
| [AAAWorld (Cardinal AI Lab, NUS)](ai-game-creation/aaaworld.md) | Benchmark: 1,001 Steam-referenced tasks → original Three.js scenes, rated by 63 vetted players (11,794 ratings, RA 0–100 + four S–D dimensions); GPT-6 Astra tops single-prompt RA, Fable 5.2 tops Elo; checklist Auto vs human Spearman 0.174; only player feedback steadily improves revisions (+5.06), Auto-driven self-improvement hurts (−3.35); trained GRA reviewer MAE ~7 | 2026-12-21 |
| [AI game creation tools compared](ai-game-creation/ai-game-creation-tools-compared.md) | Game-Anything vs OhMyGame vs OpenGame; third-party OhMyGame vs OpenGame vs Claude Code Game Studios pick by engine/code axes; plus the wider agent toolchain: skill packs, engine bridges, effects, modding, and the traditional Tripo/Blender/Unity route and hand-built Unity agent harnesses Unity Spark and Roblox Build | 2026-12-18 |
| [AnfoGame (longjiahui/ai-godot)](ai-game-creation/anfogame.md) | Windows Godot workbench: chat with an agent on the left, play the real embedded game on the right; bundles Godot AI + Cline SDK; 1-star, unverified | 2026-12-11 |
| [Awesome GameDev Agent Skills](ai-game-creation/awesome-gamedev-agent-skills.md) | 79 game-dev skills + router across 12 engines, pinned to current engine releases; model-graded routing eval by group; no image/video generation, some paid MCP skills | 2026-12-14 |
| [awesome-gpt-6.3-astra-games (momozi1996)](ai-game-creation/awesome-gpt-6.3-astra-games.md) | MIT community list of 295 browser games made with GPT-6.3 Astra or similar (Aftershock, Mossmere, Pixtown, Emberfall, OpenShanshui…); mostly 3D; status is a link check (56 verified playable); separate file of public prompts (58 units from 24 posts, later 165) | 2026-12-19 |
| [Cocos Creator + MCP, stage first](ai-game-creation/cocos-creator-mcp-stage-first.md) | Tutorial: AI-written Cocos games that spawn everything from one root script cannot be edited; drive the editor through a Cocos MCP server from Cursor so the agent builds real nodes, sprites, shaders and UI (plane-shooter demo) | 2026-12-22 |
| [Claude Code Game Studios](ai-game-creation/claude-code-game-studios.md) | Clone-and-go Claude Code template: `/prototype` brief → checked browser game → grow; studio mode with 49 agents, 75 skills (full roster and command catalog); rigor test: 1 doc vs 30 docs, the lighter build won; writes asset prompts only, no image/audio/video generation | 2026-12-16 |
| [DSH Game Studio](ai-game-creation/dsh-game-studio.md) | One-sentence 2D/3D games with live sidebar, playtests, WeChat Mini Game export, GitHub Pages publish | 2026-12-10 |
| [Game-Anything (HKUDS)](ai-game-creation/game-anything.md) | Agent harness that turns a learning topic into a browser game that doubles as an RL training environment; `ga` CLI, six-check verify, GameHub/AGX | 2026-12-10 |
| [Godogen](ai-game-creation/godogen.md) | Minimal two-skill pack (engine-guide, asset-gen) for Claude Code, Codex, Antigravity; walkthrough: cat-courier web game, asset manifest with size/path/cost, audio unlocked on first input | 2026-12-21 |
| [Godot AI](ai-game-creation/godot-ai.md) | MCP server + add-on connecting agents to a live Godot 4.7+ editor (46 tools); vendored by AnfoGame | 2026-12-11 |
| [Don't generate the whole game first: eight-stage AI game workflow](ai-game-creation/eight-stage-ai-game-workflow.md) | Essay: speed is not product ability; teardown → one-line hook → art spec → vertical-slice benchmark level → rules/presentation split → generator/solver/difficulty/similarity tools → evidence-based acceptance → data-driven iteration; starter prompt for a coding agent; second source draws stage 6 as template → generator → solver → difficulty tiers | 2026-12-22 |
| [Kidult Games' six-agent Unity workflow](ai-game-creation/kidult-games-six-agent-unity-workflow.md) | Solo dev's Claude Code harness for Unity 6 mobile games: Haiku leader, Opus designers, Sonnet programmer/UI/reviewer (no code edits), human locks at SPEC_READY and REVIEW_READY; Monster Bonk, Nook (30 days, 15 rooms); task IDs and ledgers to save quota | 2026-12-17 |
| [OhMyGame (WhiteTowerAI)](ai-game-creation/ohmygame.md) | Desktop "one-person game studio": agent builds and playtests, multimodal asset canvas, plugins, BYO agent/key, MCP | 2026-12-11 |
| [OpenGame (nexu-io)](ai-game-creation/opengame.md) | Skill + MCP game agent: 25 remixable templates, automated QA/trailers, publish to mini-game platforms and playable-ad networks | 2026-12-11 |
| [Making real pixel-art games with AI: eight rules](ai-game-creation/pixel-art-games-with-ai.md) | Translated guide: one grid (640×360, no mixels), integer nearest-neighbour scaling, one 16–64 色 palette, one light, parallax layers, whole-pixel motion, snapping generated art (most-frequent colour per cell), specs as numbers; skills codixel, pixel-art-studio, pixelcore, aseprite-ai-artist, sprite-stacking | 2026-12-19 |
| [pixelfx](ai-game-creation/pixelfx.md) | 244 code-only pixel-art effects for browser games and sprite sheets, plus an effect-making skill | 2026-12-10 |
| [Roblox Build](ai-game-creation/roblox-build.md) | Roblox's prompt-to-game tool (2D/2.5D, ~4 min per game; per-prompt cost cut ~90%): US launch 12 月 8 日, 100 万+ games created in a day, 964 *Skybound Obby* clones; creation +512% vs players +8%; Roblox disputes counts and bets on recommendations | 2026-12-17 |
| [Sac's Little Prince AI 3D game workflow](ai-game-creation/sac-little-prince-ai-3d-game-workflow.md) | Case study + guide (Mycelium Protocol): PRD → image refs → Tripo H3.1/P2.0 → Blender/Auto-Rig Pro/Mixamo → coding agents in Unity via official Unity CLI/Pipeline/MCP; asset contracts, review cameras, interaction contract; original source not yet released | 2026-12-15 |
| [Meng To's agent skills (MengTo/skills)](ai-game-creation/mengto-alderford-game-skills.md) | MIT repo of 310 SKILL.md files (12,500+ stars): Alderford ARPG (video-to-three.js spell VFX, multipart Tripo3D rigs, AAA visual QA loop), Rain Hollow bosses and dungeons, Room 07 Three.js scenes, design-grade landing-page effects; install one or two, not all | 2026-12-22 |
| [Three.js Game Skills](ai-game-creation/threejs-game-skills.md) | Ten Three.js browser-game skills led by a director skill, with VFX kit, scaffold and QA | 2026-12-10 |
| [tibo.dog and pstack (poteto)](ai-game-creation/tibo-dog-pstack.md) | Survivors-like web game made in 4 days (~1,150 PRs, no CI server, 201 万 views) by Cursor agents directed through a Grok Bot while the developer play-tested; .hot.ts no-allocation lint, no-comments lint, TLA+ state machines (11 bugs), replay anti-cheat, 124 KB budget; MIT pstack skill pack (`/poteto-mode`, `/correct`, verification skills) | 2026-12-18 |
| [TJ Codely in Unity: 《豆豆 Dusty》](ai-game-creation/tj-codely-dusty-unity.md) | Unity 中国 game agent (TJ Cowork + Kimi K3.1 Pro) turns a music-adventure design doc into an itch.io demo: minimum slice, 28 auto checks, blend-shape bug, scope cut, four-part change briefs, seven-stage workflow | 2026-12-21 |
| [mini-browser-games](ai-game-creation/mini-browser-games.md) | 106 vibe-coded single-file HTML games (MIT), SSS–E tiers, 18 archived as samey; Playwright desktop/mobile audit, real-input regressions, save tests, reviewer-role pass | 2026-12-21 |
| [Ten popular agent skills for making small games](ai-game-creation/ten-popular-game-skills.md) | One-image ranked list: higgsfield-game-generation, game-engine, multiplayer-game, game-feel, threejs-game-ui-designer, develop-web-game…; K numbers unexplained, owners not given | 2026-12-21 |
| [Unity Spark](ai-game-creation/unity-spark.md) | Unity's chat-to-game tool (closed beta, not in mainland China, no Editor export yet); internal contest winners Hyperwash (core in ~10 min, then 10–12 h), Brock & Hazel, Biscuit Hill; spec and A/B lessons | 2026-12-17 |
| [Universal Modder](ai-game-creation/universal-modder.md) | Skills + fal MCP + `um` CLI so an agent can mod PC games you own | 2026-12-10 |
| [Unreal Engine Skills for Claude Code (Epic Games)](ai-game-creation/unreal-engine-skills-for-claude-code.md) | Epic's official Claude Code plugin driving the Unreal Editor over MCP; strong security caveats | 2026-12-10 |
| [Viral AI-made web games (late 2026)](ai-game-creation/viral-ai-made-web-games-2026.md) | Six instant-play browser hits from a WeChat roundup: Aftershock, Saltline (one Fable 5.2 prompt, 8 hours, 1.4MB HTML), Swingverse, 1 in 8 billion (Claude, 4 hours), Streamer Brawl, hand-made Baper Rasta; traction figures unverified | 2026-12-17 |

## ai-industry

Market shifts around AI apps and tools: shutdowns, pivots, acquisitions and what they mean for creators.

| Article | Summary | Updated |
|---------|---------|---------|
| [GitHub's fastest-rising AI repos (week to 2026-12-16)](ai-industry/github-fastest-rising-ai-repos-mid-december.md) | One-week top-10 by star gain: Orca +19,479, dsh-Go, Sculta +11,142, Claude-BugHunter, FreeHand, REA, Ponytail, Game-Anything +6,104, HyperFrames, ECC; seven of ten are coding-agent infrastructure | 2026-12-22 |
| [The first AI app casualties (14 projects)](ai-industry/first-ai-app-casualties.md) | One-infographic list of 14 AI star products shut down, pivoted, bankrupt or absorbed: Sora standalone app, Atlas, Notion Mail, Arc, Neeva, Yupp, Rabbit R1, Humane, Relay, Character.ai (bankruptcy), Tome→CRM, Jasper→B2B, Rewind→Meta, Pi→Microsoft; unverified, no per-item sources | 2026-12-21 |
| [小猫补光灯 fill-light app](ai-industry/kitten-fill-light-app.md) | Non-coder builds a selfie fill-light app with Cursor in an hour; 小红书 comments drive 20+ updates; ¥1 Pro version tops App Store paid chart; ~三四十万 cumulative; unverified | 2026-12-21 |

## ai-video-creation

AI video, short-drama and film-making tools: agent pipelines, drama workbenches, desktop studios and the models behind them.

| Article | Summary | Updated |
|---------|---------|---------|
| [Free repos for a code-built film studio (张林不跟风 and 明见如是 lists)](ai-video-creation/free-repos-film-studio-list.md) | Two WeChat lists (13 and 15 repos, 12 shared) staged from breaking down a reference video to removing the AI look: Rea-Video, Lemo-Opuscar, Remotion/HyperFrames, EffectCraft, PixelFX, ComfyUI, Blender MCP, Unslop, Impeccable; links and author-checked stars; unverified items flagged | 2026-12-14 |
| [AI video creation tools compared](ai-video-creation/ai-video-creation-tools-compared.md) | Twenty-three AI video tools side by side: group, licence, stars, agent integration, local models; shared patterns | 2026-12-21 |
| [AID Studio](ai-video-creation/aid-studio.md) | Self-hosted Java workbench for AI comic/short dramas: pipeline, infinite canvas, director's desk, 3D previs | 2026-12-10 |
| [ArcReel](ai-video-creation/arcreel.md) | Agent-driven self-hosted workspace: novel/script/product to consistent short video, cost tracking, JianYing draft export | 2026-12-10 |
| [ArtCraft](ai-video-creation/artcraft.md) | "IDE for artists": Rust desktop app for 2D/3D compositing, posing and scene blocking before image/video generation; plus 17 native Rust Crafting Apps (PhotoCraft, FilmCraft, CADCraft…) each drivable by CLI/JSON/MCP, all alpha or in development; Studio credit pricing | 2026-12-21 |
| [Awesome Short Drama Skills](ai-video-creation/awesome-short-drama-skills.md) | Curated short-drama agent skills with blind AI-judged screenwriting evaluations | 2026-12-10 |
| [cpp-3d-styles](ai-video-creation/cpp-3d-styles.md) | 630 3D animation styles as C++ code (6-second demo + source each) and a Code to Video agent skill: edit scene/camera/lighting in code, render MP4; from a WeChat post, owner/licence unknown | 2026-12-14 |
| [CS Board (白板声画工坊)](ai-video-creation/cs-board.md) | Local whiteboard/infographic video workbench with IndexTTS voice cloning and stroke animation | 2026-12-10 |
| [DramaClaw](ai-video-creation/dramaclaw.md) | Source-available drama production line: Xia Director agent, infinite canvas, series pipeline, 3D previz, interactive stories | 2026-12-10 |
| [FreeVideo](ai-video-creation/freevideo.md) | Local MiniMax H3 inference engine (ComfyUI plugin) for consumer GPUs, down to 8 GB VRAM | 2026-12-10 |
| [lemo-animi](ai-video-creation/lemo-animi.md) | Codex/Claude Code plugin: one sentence → stop-motion short in clay, felt, puppet and five other materials; image sheets animated in code (no video model), sampled score, frame-pinned review; CC BY-NC | 2026-12-21 |
| [Five open-source digital humans](ai-video-creation/open-source-digital-humans.md) | Roundup: AIRI (Live2D/VRM companion that plays Minecraft, MIT, 52531★), Open-LLM-VTuber (voice-interruptible Live2D VTuber), Fay (GPL agent framework with MCP), LiveTalking (Wav2Lip/MuseTalk talking head over WebRTC/RTMP, Apache), Duix-Mobile (on-device SDK, custom licence) | 2026-12-22 |
| [LocAvatar (locraftapp)](ai-video-creation/locavatar.md) | Real-time local AI avatar (数字人): native C++/CUDA Vidu S3 Avatar port + local VAD/ASR/TTS/NanoVSR; 40.66 fps 768×1280 on RTX 5090; territory-restricted Vidu S3 licence, not OSI open source | 2026-12-12 |
| [huashu-art-motion](ai-video-creation/huashu-art-motion.md) | Agent skill that animates art styles in code: styles, explainer grammars, narrated films | 2026-12-10 |
| [Huobao Drama (火宝短剧)](ai-video-creation/huobao-drama.md) | TypeScript one-sentence-to-drama platform with Mastra agents and Electron app; CC BY-NC-SA (non-commercial) | 2026-12-10 |
| [IV Studio](ai-video-creation/iv-studio.md) | Electron film studio on your own ComfyUI with MiniMax H3: characters, voices, music, editor, agent chat and MCP | 2026-12-10 |
| [MiniMax H3 (video model)](ai-video-creation/minimax-h3.md) | Open-weight video model behind most tools here; capabilities, hardware and its region-restricted community licence | 2026-12-10 |
| [MotionHarness](ai-video-creation/motionharness.md) | Motion-graphics workbench for coding agents: agent writes `src/scene.js` (any web tech), browser Studio gives preview, timeline, click-to-mark edits with time/coords/screenshot, versions, MP4/ProRes/GIF export, `.vmg` packs; hooks for Claude Code/Codex/Kimi Code; 0.1.x, free for now | 2026-12-17 |
| [Nomi](ai-video-creation/nomi.md) | Local-first desktop video studio: agent splits stories into shots, storyboard, timeline, BYO models, MCP server | 2026-12-10 |
| [cinecode (sarpstar)](ai-video-creation/cinecode.md) | MIT agent skill (Claude Code best; Cursor, Codex): films written in code, no video model. One `film.html` (Canvas 2D/three.js) rendered in headless Chrome + Web Audio + ffmpeg; deterministic re-renders; Quick mode (≤3 min, ~3 approvals) and Film mode (6–8 approvals); eight looks, beat-synced MVs, saved series formats; Turkish-first voices | 2026-12-20 |
| [OpenTV / OpenDesign TV (nexu-io)](ai-video-creation/opentv.md) | Apache-2.0 local-first short-drama canvas from the OpenGame team: node DAG from script to FFmpeg master, character/style locks, Sculta 3D blockouts, multi-language spin-offs; your coding agent drives it over MCP; BYOK, ~$1.50–$3.50 per 60 s episode; 1000+ stars by 12月18日; tool/model counts disputed (README's 49 tools backed by a second article); launch-day review: only 4 templates built in today, local H3 and Astra review on roadmap. | 2026-12-20 |
| [Vidu S3 (Shengshu Technology and Tsinghua)](ai-video-creation/vidu-s3.md) | Real-time streaming video model family: Avatar (talk to a portrait, props/outfit/background changes mid-stream) and Editing (live camera or video edits); Pro MoE backbones (132.8B/23.6B active for Avatar), Mini dense; ~0.5 s chunks; Studio needs 8 NVIDIA GPUs; territory-restricted Community Model License; consumer-GPU claim disputed | 2026-12-19 |
| [连镜 (zaylora/video-canvas)](ai-video-creation/video-canvas.md) | MIT self-hosted multi-user video workbench: Drama Studio (novel → episodes, shared characters/voices), Marketing Studio (product + reference video → promo scripts and videos), node canvas with agent 小镜, 3D director's desk; 20+ sandboxed provider plugins, credits/billing, `vc` CLI + agent skill; v0.8.5 | 2026-12-17 |
| [Open AI Canvas (影策)](ai-video-creation/open-ai-canvas.md) | Go/TypeScript novel-to-film pipeline plus infinite canvas, canvas agent and admin/credits backend | 2026-12-10 |
| [Openfield](ai-video-creation/openfield.md) | AI Power Grid's ComfyUI-based short-video studio: product shorts, restyle, swaps, effects; local GPU or Comfy Cloud | 2026-12-10 |
| [OpenMontage](ai-video-creation/openmontage.md) | Agentic video production system where your coding agent is the orchestrator; pipelines, skills, governance, budgets | 2026-12-10 |
| [Popost](ai-video-creation/popost.md) | Agent skill that remakes viral social videos and carousels from a link into editable HTML projects (canvas editor, video Studio, CapCut draft); 14 platforms, 200+ templates; Apache-2.0 plus no-SaaS/resale terms | 2026-12-21 |
| [PRINTFILM](ai-video-creation/printfilm.md) | Comic-drama and marketing short-video platform: script, storyboard, image-to-video, composite | 2026-12-10 |
| [SeaArt (海艺互娱)](ai-video-creation/seaart.md) | Closed commercial AI image/video platform and community (6500万+ users): no own base model; open Flux/SDXL/Wan/HunyuanVideo plus resold Kling/Veo/GPT Image; earns from subscriptions, Stamina credits and a Remix/creator community | 2026-12-14 |
| [shuohao-skills (eternityspring)](ai-video-creation/shuohao-skills.md) | Apache-2.0, agent-agnostic: seven short-drama skills from novel to H3/Seedance storyboard packs (outline, characters, character-refs, art, script, staging, storyboard); 60+6 quality gates checked by zero-dependency Node scripts, each with a breaking test (1559 assertions); draggable top-view opening staging; no API key; Chinese-first, macOS-only verified, author sells a paid studio | 2026-12-20 |
| [Short-Drama Factory](ai-video-creation/short-drama-factory.md) | Script-only agent skill for Douyin/Hongguo short dramas with format tiers, genre tracks and automated compliance checks | 2026-12-10 |
| [Story to Hand-drawn Video](ai-video-creation/story-to-handdrawn-video.md) | Skill + Remotion renderer turning Chinese stories into hand-drawn diary-comic animation | 2026-12-10 |
| [Toonflow](ai-video-creation/toonflow-app.md) | MIT short-drama/comic video platform: infinite canvas, 3D previs, per-shot generation, MCP/A2A, plugins; 3D grey-box previs (64 sets, 8 万多件 assets) before paid generation; three-layer director/crew/QC agents; port 3000 has no auth | 2026-12-21 |

## content-tools

Tools for collecting, monitoring and publishing social-media content.

| Article | Summary | Updated |
|---------|---------|---------|
| [麦田 Maitian (mdldm-maitian)](content-tools/maitian.md) | MIT local hub + publish skill + Chrome extension: one video filled on Bilibili, Douyin, Xiaohongshu, Channels, YouTube, X, Instagram; Chinese platforms stop for your click; daily metrics, 1/3/7-day reviews, UTM conversion, Feishu cards; zero npm deps; README's platform pitfalls | 2026-12-22 |
| [AiToEarn](content-tools/aitoearn.md) | MIT agent platform (30780 stars): create with video/image models, publish to 14+ CN and global platforms, auto-engage via browser extension, CPS/CPE/CPM promotion marketplace; MCP + Codex/豆包 plugins; Relay uses vendor OAuth credentials | 2026-12-21 |
| [CreatorHub (multi-platform content workbench)](content-tools/creatorhub.md) | Local FastAPI panel to monitor, scrape, download and publish across Douyin, Xiaohongshu, TikTok, Bilibili, YouTube and more; source-available license | 2026-12-10 |

## game-design-cases

Case studies of individual games (AI-made or not): design choices, launch tactics and market results worth learning from.

| Article | Summary | Updated |
|---------|---------|---------|
| [《沙堡 / Sandcastle》](game-design-cases/sandcastle.md) | Cozy Steam sandbox (Bubblebird, 25 元): wet-sand physics where moisture and pressure decide collapse, waves erode walls, sluice-gate moats, starfish unlock 10 beach layouts; 97% of 180 day-one reviews | 2026-12-21 |
| [Starglade](game-design-cases/starglade.md) | Three.js browser 5v5 MOBA: 200 Pilots, three reskinnable arenas, local bots, optional online rooms with bot takeover on disconnect, offline PWA; source public but no licence | 2026-12-21 |
| [Browser games, toys and portals roundup](game-design-cases/browser-games-and-toys-roundup.md) | Two lists of no-install sites as reference designs: arcade collections, OGS Go, PhET, Stålberg's Planet, Paint Toys, 归线; plus portals (Y8, CrazyGames, Poki), the 237,825-file Flash archive, an ARG portal, single-page mahjong and 合成大西瓜; emulator-site rights caution | 2026-12-21 |
| [Casual-game mechanic mashups (一周游语 Vol.168)](game-design-cases/casual-mechanic-mashups-late-2026.md) | Weekly review of seven new hybrid-casual mobile games stacking Jam, Loop, Block Out, Sort, car-jam and pixel-blast with Smash Fest-like move limits; Melt Blocks! top (8/10, ASMR feel); theme swaps read as pseudo-innovation; physics feel decides scores | 2026-12-21 |
| [Century Games (点点互动): mass-testing casual games](game-design-cases/century-games-casual-horse-racing.md) | 18+ overseas tests in 2026 incl. 7 Sort/Screw/Jam; took 3 of the 11 Merge-2 games (of 661) passing US$1M; SLG playbook (patience, reused UA, 10-year view), parallel theme/art horse racing, hard stop-losses; estimated hit rate 3%–5% per greenlit project | 2026-12-17 |
| [CurseForge creator rewards](game-design-cases/curseforge-creator-rewards.md) | Free mods and custom content paid from a 70% ad/subscription pool: points at 0.05 美元, no fixed per-download rate, 60-day login and Release-status traps, Sims 4 Studio as a no-code entry, Payoneer payout | 2026-12-21 |
| [Dear Passengers (FLEXUS Games)](game-design-cases/dear-passengers.md) | "Airline Overcooked" physics co-op game: 200万 Steam wishlists (#3 most-wishlisted), Android-first launch in Sensor Tower's August top 7 by download growth; Insightrackr UA estimates: Admob 37.2% + Mintegral 32.32%, 88.98% video, Brazil/Japan/US spread; crisis → teamwork → punchline creatives, streamer split-screens | 2026-12-21 |
| [The other half of an AI-game jackpot](game-design-cases/ai-game-survivorship-and-distribution.md) | Essay: a Korean student's AI-made game (21万 copies, ~118万美元) vs the denominator (0.06% of WeChat mini-game developers, Steam median 347美元); ad rules reward certainty; AI lowers everyone's bar; the hit's real edges were category and a Next Fest / 10万-wishlist run-up | 2026-12-22 |
| [Why some AI-made Steam games sell](game-design-cases/ai-made-steam-games-that-sell.md) | 《转运军团》 (200,000 copies), 《装备大师》 (20,000+ players), CODEX MORTIS at 76–83% positive vs pulled reskins: small closed loop, locked palette, hotfixes; four rules (roguelike/cards, lock art, Godot text engine, free demo first) | 2026-12-22 |
| [Defilade (RBGames)](game-design-cases/defilade.md) | Solo modern-war base-building RTS: #1 Steam top seller by revenue on its 2026年12月15日 launch, 16,195 peak CCU, 84% positive, 20万 wishlists; keeps base building but hands micro to autonomous soldiers; AI only for peripheral assets (disputed by players); dev is a touring musician with ~30 years of RTS; survival-driven soldiers on behaviour trees, not generative AI; Godot, 2D art dropped for orthographic 3D; readability and scope risks; SteamDB est. 60K copies / $1M+ in two days, reviews down to 78%, Bleszinski/Vávra reactions | 2026-12-21 |
| [Dirt Town (Skyturns)](game-design-cases/dirt-town.md) | Solo Swedish dev's earthmoving sandbox: 22.3万 copies, 360万美元 in about ten days (VGI estimate), 27079 peak CCU; deep soil and water simulation, felt road-building, demo first, editor and Workshop for retention | 2026-12-17 |
| [《卷尺人》 Tape Man](game-design-cases/tape-man.md) | Non-AI dev diary: GMTK 2024 two-day jam prototype (throw tape measures to measure rooms) to a ~4 小时 Steam puzzle game in 一年半; mechanics borrowed from Leap Year, Öoo and Elechead; save-point tape recall enables cross-screen puzzles; arrows for one-way walls; better unintended solutions made intended | 2026-12-19 |
| [Web game monetization platforms (11 routes)](game-design-cases/web-game-monetization-platforms.md) | WeChat survey of 11 web-game platforms by route: portals (CrazyGames Basic Launch 7到21天, 7 days + 500 plays; Poki 1亿 monthly players, free Playtesting; Coolmath ad-free licensing), networks (GameDistribution, GamePix, GameMonetize, Yandex, JioGames), licensing/social (Arkadium 75%, Meta Instant Games, Y8); five questions before comparing shares | 2026-12-19 |
| [《沙威玛传奇》 Shawarma Legend](game-design-cases/shawarma-legend.md) | Jordanian solo dev's two-year shawarma-shop game: #1 China App Store free chart on 2024年10月18日 (Honor of Kings 5th), 15亿 short-video views; AI cloned his voice for greetings in 14 languages (the viral 让我们说中文！), plus menu art and an AI co-written theme song; parallel-order assembly loop where upgrades add work | 2026-12-21 |
| [Where a solo AI-made game earns money (4 platforms)](game-design-cases/four-platforms-for-solo-ai-games.md) | Solo dev's ledger: WeChat mini games (30 元, ads-only 50% cash, 74% free search traffic, ad-preload fix 12.31→69.46 元 eCPM), Steam (66% under US$1,000; W-8BEN cuts withholding to 10%), App Store (15% small-business cut, mainland blocked by 版号), Poki/CrazyGames (0 元, 50–60% ad share, strict curation); three routes | 2026-12-19 |
| [Retention design for AI-made casual games](game-design-cases/retention-design-for-ai-made-games.md) | KKLeoAI essay: AI solved development, not design; lessons from 羊了个羊 (daily challenge, social failure), Gossip Harbor (meta game, LiveOps) and Royal Match (polish, ~100 levels per two weeks, 61.5% paid UA); four-layer retention pyramid; solo-dev LiveOps stack | 2026-12-17 |

## game-engines

Game engines and their runtimes, editors and tooling.

| Article | Summary | Updated |
|---------|---------|---------|
| [Game vs graphics vs rendering engines](game-engines/game-graphics-rendering-engines-landscape.md) | Infographic survey: game ⊃ graphics ⊃ rendering engine, with a comparison matrix; open-source engines by layer with licences (Unreal, O3DE, Godot, Flax, Bevy, Cocos, Stride, Wicked; OGRE, OSG, VSG, Diligent, The Forge, Falcor, Three.js; Filament, OSPRay, Cycles, MoonRay, LuxCore, Appleseed, ProRender, PBRT, Mitsuba) | 2026-12-22 |
| [Eteru-ThreeJS-VFX (SunneV)](game-engines/eteru-threejs-vfx.md) | Apache-2.0 zero-install browser VFX studio (Three.js/WebGL 2), vibe-coded for a Bevy game: 4,930 seeded presets, Creative/Combat/Scenes/Survival workspaces, LOD, export to Three.js, GIF/WebM and shader atlases for Bevy, Godot, Unity, Unreal; 24-tool MCP server | 2026-12-22 |
| [Three.js skill VFX in xianmen](game-engines/threejs-skill-vfx-xianmen.md) | Dev log: ninety spells from three vendored three.js reference engines; 16 ability classes + flat derive() params; GLSL ice in world/local space; instances store dice not sizes; log-depth, ground-height and renderer-state patches | 2026-12-21 |
| [Cocos Engine (Cocos Creator runtime)](game-engines/cocos-engine.md) | Open-source C++/TypeScript runtime behind the Cocos Creator editor: platforms, GFX backends, render pipeline, build and contribution workflow | 2026-12-10 |

## interactive-learning

Interactive, often 3D, browser-based teaching materials and the tools to build them.

| Article | Summary | Updated |
|---------|---------|---------|
| [电学实验沙盒 (junior-high electricity lab sandbox)](interactive-learning/electricity-lab-sandbox.md) | Teacher-built free web page: textbook-matched electricity kit, safe shorts, non-ideal voltmeters and bulbs, one-click wiring-to-schematic with Chinese textbook symbols; part of a 200 多个-experiment platform; "open source" claim unverified (no repo) | 2026-12-19 |
| [Interactive 3D textbooks and learning sites (Livebook, Every Joule, Designed to Scale, Electronics 101)](interactive-learning/interactive-3d-textbooks.md) | Two open-source Three.js textbooks (PEP physics/chemistry/geography; energy-stores 3D book) and two interactive sites (system design; beginner electronics, now 68 lessons in 10 chapters, idealised model not SPICE); cautions on simulations and AI-made teaching pages | 2026-12-19 |
| [Papermorph (DozenTwelve)](interactive-learning/papermorph.md) | MIT Claude Code/OpenCode skill: book PDF or story to static narrated, animated web lessons with graded quizzes, puppet picture books, documentaries/shorts or playable pages; narration-driven timing (`timings.js`), self-check scripts, 1080p MP4/SCORM export; ~US$10–18 per illustrated chapter (README, per one article) | 2026-12-15 |

## open-source-games

Catalogues of open-source games, remakes and engine re-implementations.

| Article | Summary | Updated |
|---------|---------|---------|
| [Open source games list (bobeff/open-source-games)](open-source-games/open-source-games-list.md) | Curated CC0 list by genre; engine re-implementations, decompilations, official source releases and original FOSS games | 2026-12-10 |
| [Water Sort Puzzle (Evgeny-/water-sort)](open-source-games/water-sort.md) | MIT browser water-sort game (TypeScript, Three.js): 3D water, four 25-level difficulty tracks, six mechanics (jar, orders, locks, valve, mini flask, hidden layers); levels generated once, solver-checked and hardened to a planning-effort curve | 2026-12-17 |

## speech-and-voice

Local speech AI: recognition, synthesis, voice cloning, speaker ID and diarization.

| Article | Summary | Updated |
|---------|---------|---------|
| [Picking an AI voiceover model](speech-and-voice/five-ai-voiceover-models.md) | Five picks by need: MiniMax Speech (Chinese), Qwen3-TTS and Fish Speech (open, self-hosted), ElevenLabs (most human), VibeVoice (long multi-speaker); four consent rules and three pre-upload questions | 2026-12-22 |
| [VibeVoice (Microsoft)](speech-and-voice/vibevoice.md) | MIT speech model: 10-second voice cloning, four-speaker dialogue, 90-minute single runs, ~200 ms streaming; once pulled over deepfakes, back with watermarks; 8GB/16GB VRAM; single-article claims | 2026-12-14 |
| [Haru-4B (Higurashi AI)](speech-and-voice/haru-4b.md) | Open 4B full-duplex spoken dialogue model on Qwen3.5-4B: three summed streams, 7.5Hz continuous latents, one-step MeanFlow head; 4000 万 hours of real speech, 160+ languages; ~65 ms on an M1 Max; PyTorch/MLX/vLLM-Omni | 2026-12-14 |
| [Ming Voice (JMS1717)](speech-and-voice/ming-voice.md) | MIT always-on local voice assistant on Ming-3.0-audio-tiny (9.3B MoE, 2.7B active): ~0.23 s reply via speculative generation with rollback, Smart Turn v3, echo guard and fused Triton/HIP-graph kernels on AMD; tools, Home Assistant, Wyoming, OpenAI-compatible API; 16 GB+ VRAM, no Apple Silicon | 2026-12-18 |
| [Voicebox (jamiepine)](speech-and-voice/voicebox.md) | MIT local voice studio (Tauri, 63416 stars): 9 TTS engines in 23 languages, cloning and voice design, stories timeline, dictation hotkey, Whisper/Parakeet STT, MCP `voicebox_speak` for agents, OpenAI-compatible API; OmniVoice weights non-commercial | 2026-12-22 |
| [VoiceStudio (debpalash)](speech-and-voice/voicestudio.md) | AGPL local-first voice studio (Electron + mobile + Docker): cloning, voice design, video dubbing, dictation, transcription, audiobooks over dozens of engines (default OmniVoice, CosyVoice 3, IndexTTS 2.5…); local API + MCP; claims 646 languages; default weights CC-BY-NC; Pro/Cloud paid tiers | 2026-12-17 |
| [mica-voice and a local Java voice lab](speech-and-voice/mica-voice-local-voice-lab.md) | Java SDK over sherpa-onnx; a week-long build of an offline family-video archiver: seven int8 CPU models (~846MB), video→speaker-labelled transcript pipeline, facade gaps and workarounds, honest accuracy limits | 2026-12-14 |
