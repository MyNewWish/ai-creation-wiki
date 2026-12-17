# 连镜 (zaylora/video-canvas) — README (English)

> Source: https://github.com/zaylora/video-canvas (README.en.md at commit 14e688ab03f42f67934fdf9d2e4133ad187de029, committed 2026-12-17)
> Collected: 2026-12-17
> Published: Unknown

> **Note:** MIT-licensed open-source README, snapshotted whole (images and badges stripped). Repository metadata from the clone: LICENSE is MIT (Copyright (c) 2026 Smooth); VERSION file 0.8.5; CHANGELOG top entry "[0.8.5] - 2026-12-14" (adds Atlas Cloud image/video channel, email verification-code login); earliest changelog entry "[0.2.4] - 2026-10-09". Star count not collected (GitHub API not available for this repo in this session). The repo also ships `cli/` (video-canvas-cli, beta, needs Node 22.18+, device-code login, `vc skill install` installs a bundled skill into Claude Code, Codex and other terminal assistants), `agent/` (TypeScript canvas Agent service; the CLI README calls the canvas Agent 小镜), `backend/` (Go) and `web/`.


# 连镜

**Got an idea? Make the video.**

Take the barrier out of AI video creation, so everyone can turn their own ideas into reality.

Import a novel, a set of product images, or just a passing thought.
连镜 breaks it into characters and shots, connects the steps on a canvas, and turns it into video, one step at a time.

[Live demo](https://canvas.vbing.site) · [What you can do](#what-you-can-do) · [Self-hosting](#self-hosting) · [简体中文](README.md)

## Sponsorship

      <strong>Thanks to GrooRoute Pro for sponsoring 连镜</strong><br />
      GrooRoute Pro provides an API for text and image models.<br />
      <a href="https://grooroute.pro/sign-up?aff=Rjxg"><strong>Sign up for GrooRoute Pro →</strong></a>

## What you can do

### Drama Studio: turn a novel into a short drama

- Import a long script or novel, and AI reads it to produce a story outline and episode scripts.
- Characters, scenes and props are broken out and managed as shared assets.
- Shots are turned into video; a character's main image and voice are carried automatically into every shot that uses that character.

    <th width="50%">Overview</th>
    <th width="50%">Script and outline</th>
    <th>Characters and scenes</th>
    <th>Storyboard and prompt rewrite</th>
    <th>Storyboard and video</th>
    <th>Voice library</th>

### Marketing Studio: turn product images into promo videos

- Upload a product image, a model image and a reference video, then pick the platform, video model, aspect ratio and duration.
- AI first sorts out the product's selling points, breaks the reference video into shots, then writes a follow-the-reference script and original creative scripts.
- The generation prompt can be edited by hand. Generate everything at once, or regenerate a single video.

    <th width="50%">Marketing Studio home</th>
    <th width="50%">Script and video workspace</th>

### Infinite canvas: connect things any way you like

- Connect text, image, video and audio nodes. The output of an upstream node is used directly as a reference for downstream generation.
- Chat with the Agent inside the canvas. It can create, edit and arrange nodes and search the web, and its changes can be undone.
- Outpaint and edit images; trim videos and capture frames. Every generation keeps its version history, and you can switch between versions at any time.

### And more

- **3D director's desk**: Compose shots with mannequins, props and multiple cameras, then export camera views as videos and first-frame images back to the canvas.
- **Home conversations**: Pick a model and parameters on the home page and generate right away. Results are kept as a conversation and can be retried, edited, or used as references for the next generation.
- **Personal asset library**: Upload media and organize it in folders. Generated results can be added in one click and placed back onto any canvas.

## Get started in three steps

1. Open the [live demo](https://canvas.vbing.site) and register.
2. Share your idea or import your material: write what you want to make on the home page, or import a script, a novel or product images.
3. Let AI break it down, then connect the steps into a video: confirm each step in a studio, or connect nodes into a flow on the canvas and generate.

## Supported models

More than 20 built-in model protocol plugins:

| Type | Built-in plugins |
| ---- | ---------------- |
| Text | OpenAI, Anthropic |
| Image | OpenAI, OpenAI-compatible (chat-based image generation), Doubao (Volcengine Ark), Alibaba Bailian |
| Video | Sora, Google Veo (Gemini API / Vertex AI), Doubao (Volcengine Ark), Jimeng, Kling, Vidu, MiniMax Hailuo, Alibaba Bailian, xAI, New API gateway |
| Audio and music | Doubao (Volcengine speech), SunoAPI (music, lyrics), Incho |

When you self-host, which models you can actually use depends on what you configure and enable in the admin console channels. Missing a provider? Write a JS file following the [plugin contract](backend/docs/plugin-contract.md) and upload it.

## Self-hosting

Want to share it with a team, or keep your data in your own hands? 连镜 can be self-hosted with one command.

- **Shared by many users**: accounts, credits (frozen on submission, charged on success, refunded on failure or cancellation), online top-up, usage records and audit logs, all in the admin console.
- **Bring your own models**: each provider protocol is a JS plugin running in an isolated process with no network, file or timer access. Channel keys are stored encrypted and are write-only; the canvas Agent is a separate service and holds no channel keys.
- **Choose where assets live**: local disk by default; in production you can add Alibaba Cloud OSS, Tencent Cloud COS, AWS S3 or Cloudflare R2 in the admin console and choose a default.
- **Upgrades can be rolled back**: the database is backed up before every upgrade and any failed step reverts to the previous version. A super admin can also upgrade from the admin console.

### Deploy with Docker

The server needs [Docker](https://docs.docker.com/get-docker/) (with Compose v2) and `curl`. There is no need to clone the repository:

```bash
curl -fsSL https://raw.githubusercontent.com/zaylora/video-canvas/master/scripts/deploy.sh | bash
```

When it finishes, open `http://{your-ip}:38080`. When accessing through an IP or a domain, pass the matching address with `--origin`, e.g. `bash -s -- --origin http://{your-ip}:38080`; otherwise the cross-origin check rejects requests.

> Before running a remote script, read [`scripts/deploy.sh`](scripts/deploy.sh) and make sure you are comfortable with what it does.

### First run

1. Open the app and register. The first account in the system becomes the super admin.
2. Go to **Admin console → Channels**, choose a provider plugin, enter the Base URL and API key, and save once the connectivity check passes.
3. Fetch or create models under the channel, validate them and enable them.
4. Go back to the home page to generate, or create a canvas and organize the generation flow with nodes.

### Updates

To update to the latest release:

```bash
curl -fsSL https://raw.githubusercontent.com/zaylora/video-canvas/master/scripts/update.sh | bash
```

For custom ports, domains, pinned versions, rollback and the full production configuration, see [Production Docker deployment](docs/docker-production.md) (Chinese).

<details>
<summary>Architecture</summary>

```mermaid
flowchart LR
  Web["Web<br/>React + React Flow"] -->|"HTTP / WebSocket"| API["Backend<br/>Go + Gin"]
  API --> PG[("PostgreSQL")]
  API --> Redis[("Redis")]
  API -->|"reverse proxy after login check"| Agent["Agent service<br/>TypeScript + SQLite"]
  Agent -->|"Platform API: canvas / model proxy / billing"| API
  API --> Runner["plugin-runner<br/>JS plugin sandbox"]
  Runner --> Providers["Model providers"]
```

</details>

## Documentation

Most documents are currently in Chinese.

| Topic                                     | Document                                                                                                |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Development setup, architecture, releases | [Development guide](docs/development.en.md) · [Contributing](CONTRIBUTING.en.md)                         |
| Production deployment                     | [Production Docker deployment](docs/docker-production.md)                                               |
| Backend structure, configuration, API     | [backend/README.md](backend/README.md)                                                                  |
| AI admin API, plugin contract             | [admin-ai-api.md](backend/docs/admin-ai-api.md) · [plugin-contract.md](backend/docs/plugin-contract.md) |
| Product and interaction design            | [docs/design/](docs/design/)                                                                            |
| Changelog                                 | [CHANGELOG.md](CHANGELOG.md)                                                                            |

## Contributing

Issues, feature requests and pull requests are welcome. If you use 连镜, we would also love to hear about your creations, your workflow and any problems you run into.

Before contributing, read the [contributing guide](CONTRIBUTING.en.md) (how to file issues and open pull requests) and the [development guide](docs/development.en.md) (environment setup, coding standards, pre-submit checks).

If 连镜 is useful to you, a ⭐ Star helps more creators find it.

Thanks to everyone who has contributed to 连镜:

## Community

- [LINUX DO](https://linux.do)

## Contact

    <th>Contact the author</th>
    <th>WeChat group</th>

## License

[MIT](LICENSE)
