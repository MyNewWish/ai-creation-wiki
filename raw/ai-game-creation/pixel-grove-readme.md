# goemon-labs/pixel-grove — README snapshot and llms.txt header

> Source: https://github.com/goemon-labs/pixel-grove (README.md, llms.txt); catalog https://goemon-labs.github.io/pixel-grove/ (the repo's GitHub Pages site, not fetched directly; its files are in the repo)
> Collected: 2026-12-31
> Published: repository created 2026-12-21; last push 2026-12-31

> **Note:** CC0 1.0 README, snapshotted with images removed. GitHub metadata at collection: 237 stars, CC0-1.0. In the clone, collection/ is about 432M of JS sprite batches.

# Pixel Grove

**Zero images. 44,000 animated pixel art sprites in pure JavaScript (CC0).**  
**画像ファイル0枚。HTML/JSのコードだけで動くドット絵 44,000点（無料・商用利用OK）。**

---

## Highlights / 特徴

- **8,800 Subjects × 5 Art Styles = 44,000 Sprites (Complete)**  
  `8-bit` / `16-bit` / `1-bit (Monochrome)` / `Hi-Bit` / `Isometric` — all drawn consistently per style (not simple resizes or recolors).
- **100% Pure JS Canvas, 12fps Animated, Zero Dependencies**  
  No external image files, no broken asset paths, no build step required. Just paste and draw.
- **Export in Any Format from the Web Catalog**  
  One-click **Copy JS**, **Copy SVG**, **PNG (1x / 2x / 4x)**, **Sprite Sheet PNG**, **Animated GIF**, **HTML**, **JS**, or **Bulk / Individual Download**.
- **AI / Vibe-Coding Friendly**  
  Includes [`llms.txt`](./llms.txt) so coding agents (Claude Code, Cursor, Codex, etc.) can look up subjects and drop animated sprites straight into your app or game.
- **Free & Commercial Use OK (CC0 1.0)**  
  No attribution or notice required. Continuously growing whenever spare AI tokens are available.

---

## Browse & Export / Web図鑑で探して使う

Open the live catalog to browse by art style, search in Japanese or English, switch styles side-by-side, and export directly:

👉 **https://goemon-labs.github.io/pixel-grove/**

### Quick Code Example (3 lines)

Every sprite is a self-contained function returning an HTML `<canvas>` for the given frame number (12fps loop):

```html
<script>
  // Paste any sprite function copied from Pixel Grove (e.g. fox_16bit)
  let frame = 0;
  document.body.append(fox_16bit(0));
  setInterval(() => fox_16bit(++frame), 1000 / 12);
</script>
```

Drawing inside a game loop:

```js
ctx.drawImage(knight_16bit(frame), player.x, player.y);
```

---

## Made with Pixel Grove? Get Featured! / 使用作品ギャラリー（Showcase）

No contact or credit is required to use Pixel Grove.  
However, if you build a game, app, or website with it and let us know, **we'll feature your project with a link on our [Showcase page](https://goemon-labs.github.io/pixel-grove/#showcase) and shout it out on X!**

連絡不要・クレジット不要で自由に使えますが、**「このゲーム／サイトで使ったよ！」と教えていただければ、公式サイトの [Showcase（使用作品一覧）](https://goemon-labs.github.io/pixel-grove/#showcase) に無料で掲載＆Xでもご紹介します！**

- **X (Twitter)**: Mention [`@Goemon_Tokyo`](https://x.com/Goemon_Tokyo) with your project URL
- **GitHub**: [Open a Showcase Issue](https://github.com/goemon-labs/pixel-grove/issues/new?title=%5BShowcase%5D%20)

---

## About & Updates / 制作について

Pixel Grove started as an experiment using spare Codex tokens to generate self-contained, animated pixel art directly in code rather than image generators. New sprites will keep being added whenever spare tokens are available.

**Have a sprite request?** Reply or mention [`@Goemon_Tokyo`](https://x.com/Goemon_Tokyo) on X — popular requests will be prioritized in upcoming batches!

- **Catalog**: https://goemon-labs.github.io/pixel-grove/
- **Creator**: [@Goemon_Tokyo](https://x.com/Goemon_Tokyo)
- **License**: [CC0 1.0 Universal (Public Domain Dedication)](./LICENSE)

## llms.txt header (facts)

- "Pixel Grove — AI & Developer Sprite Index": pure JavaScript animated pixel art sprites (12fps, HTML5 Canvas, CC0 1.0 Public Domain). Last Updated: 2026-12-31. Totals: 8800 subjects, 44000 sprites across 5 styles (8bit, 16bit, mono, hi, iso).
- Each batch file collection/{batch}-{style}.js registers 10 sprites via window.pixelBatch(key, [fn0..fn9]); a sprite factory returns draw(frame) onto an HTMLCanvasElement.
- The index lists ID, key, Japanese name, category and styles per subject; categories include 人物 (people), 動物 (animals), 魔物 (monsters), 装備 (equipment), 道具 (tools), 食べ物 (food), 建物 (buildings), 効果 (effects), Web UI and ゲームUI (game UI).
