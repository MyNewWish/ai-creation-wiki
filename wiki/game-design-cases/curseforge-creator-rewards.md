# CurseForge creator rewards: earning from free mods and custom content

> Sources: 百姓出海 (WeChat), 下载免费照样拿美元分红：普通人切入CurseForge游戏外观与轻包的真实账本, 2026-12-21
> Raw: [2026-12-21-curseforge-creator-rewards-real-ledger](../../raw/game-design-cases/2026-12-21-curseforge-creator-rewards-real-ledger.md)
> Updated: 2026-12-21

> **Status:** single source. The article cites CurseForge's creator pages and help centre, but those figures were not checked against them here.

## Overview

CurseForge is the biggest distribution site for game mods and custom content. Players download for free, and creators are paid from a share of the site's ad and subscription revenue. The article walks Chinese side-hustlers through how the money works, which entry points need no code, and the traps in outdated guides. For this wiki it is a **revenue channel for small game assets**: the kind of recolours, furniture sets and resource packs that AI image and 3D tools can speed up.

## How the money works

- **Revenue split:** 70% of ad and subscription revenue goes to creators and 30% to the platform. The article says creators have earned a cumulative 3,620 万美元.
- **A pool, not a fixed rate.** Each month a creator pool is cut from revenue and paid out daily as points, weighted by each project's relative download popularity. There is **no fixed rate per thousand downloads**, so old guides that quote one are out of date.
- **Fixed conversion:** 1 point = 0.05 美元, so 20 points make $1.
- **Realistic earnings:**
  - a new small pack with a few hundred to a few thousand downloads in its first weeks earns tens to one or two hundred 元;
  - steady creators earning hundreds of dollars a month or more get there by updating dozens of long-tail items in one niche.
- **Rules that quietly stop your earnings:**
  - no login for more than 60 days pauses points on all your projects;
  - points expire after 3 years;
  - new projects show zero until they pass an internal popularity threshold, so a dozen days at zero is normal.
- **Payout:** mainland-China creators redeem points to Payoneer.
  - Cut-off is midnight on the last day of each month, and payment comes in the first week of the next month.
  - The Payoneer email must not contain a plus sign or similar alias characters.
  - Withdrawing to a local bank costs from about 1.2%.

## Where a non-coder can start

| Route | Tools | Notes |
|---|---|---|
| The Sims 4 clothes and furniture recolours | free Sims 4 Studio plus an image editor | The Sims 4 custom content section has 143,037 public projects: sweaters, hairstyles, ornaments, house blueprints. No code needed. |
| Minecraft resource packs and light modpacks | official launcher, config files | Combine only mods the site permits; never copy others' code from elsewhere. Top library mods have hundreds of millions of downloads, so aim for the mid tier. |
| Rule packs and script widgets | text editor, the game's SDK | Needs coding and English documentation. |

**Submission checklist:**

- clear English titles and descriptions;
- standard ZIP packages of up to 2GB;
- clean in-game preview screenshots;
- after approval, set the file tag and project status to **Release**, not Alpha or Beta. Otherwise the client store won't surface the project.

## Myths in old guides

- **Pricing every mod for sale.** Paid mods, as in ARK: Survival Ascended, are a selected exception for partner games. They require fully original IP, standalone operation and public buyer feedback. Almost everyone else publishes for free and lives on the ad share.
- **Needing Twitch for two-factor.** That is out of date. CurseForge now has its own two-step verification.

## Why it matters for AI creators

The model rewards **volume of small, consistent items in one niche**, which is where AI asset tools help most. Recolours and furniture sets from image tools, small 3D props, and texture variants all fit. The risk is the same as in [mini-browser-games](../ai-game-creation/mini-browser-games.md): near-duplicates pad the count but don't earn downloads. Check the platform's own rules on AI-generated content and IP before relying on AI assets. The article does not cover them.

## See Also

- [小猫补光灯](../ai-industry/kitten-fill-light-app.md): another small-product income story with corrected numbers
- [TRELLIS.2](../ai-3d-and-motion/trellis-2.md): fast image-to-3D for props
- [Retention design for AI-made casual games](retention-design-for-ai-made-games.md)
