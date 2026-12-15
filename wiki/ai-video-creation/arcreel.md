# ArcReel

> Sources: ArcReel (Pollo3470 and contributors), ArcReel GitHub README and repository metadata, collected 2026-12-10
> Raw: [arcreel-readme](../../raw/ai-video-creation/arcreel-readme.md)
> Updated: 2026-12-10

## Overview

ArcReel (ArcReel/ArcReel, Python, AGPL-3.0) is an open-source, self-hosted, agent-driven AI video production workspace. Its README is in Chinese. It turns novels, finished scripts or product material into short videos with:
- consistent characters
- a controllable process
- trackable cost
- output you can keep editing

As of collection: 7494 stars; created 2026-02-07. The repo's topics include `claude-agent-sdk`.

## How it works

- **Three project types:** narration/commentary, drama, and ads/short films.
  - Narration and drama projects confirm a script plan first.
  - Ad projects go straight to a formal script.
- **Video generation modes:**
  - storyboard-image-to-video: the storyboard frame is the first frame
  - reference-to-video: built from "video units" plus reference assets
- **Consistency.** Character, scene and prop reference assets are reused across shots, and generation history is kept so you can compare and roll back.
- **Cost.** Per project you configure text, image, video and voice providers. You see a cost estimate before generating and actual usage afterwards.
- **Output.** A playable video, or a draft exported to the mainland-China version of 剪映 (JianYing) for further editing. CapCut compatibility is stated as unverified.

## Deployment

Docker Compose. The web UI runs on port 1241, with default user `admin`; if `AUTH_PASSWORD` is empty, a random password is generated. The README warns that the port binds to all interfaces, so put it behind auth plus an HTTPS reverse proxy, VPN or tunnel before allowing remote access.

## Licence

AGPL-3.0 with extra terms in NOTICE. A commercial licence is available on request for deployments, white-labelling or redistribution without AGPL obligations.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [DramaClaw](dramaclaw.md)
- [AID Studio](aid-studio.md)
