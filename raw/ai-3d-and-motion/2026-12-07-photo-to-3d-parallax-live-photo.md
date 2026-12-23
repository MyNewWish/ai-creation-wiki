# 做个工具，给照片转创意3D live效果！ (A tool that turns photos into creative 3D Live effects)

> Source: https://mp.weixin.qq.com/s/qZts1PhrDR387fI7zvtF6w
> Collected: 2026-12-23
> Published: 2026-12-07 (WeChat account 蓝发少年Linky)

> **Note:** The full article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. The article links no code repository; the tool appears to be personal.

## Facts the wiki cites

- Inspired by Apple Photos' feature, the author assembled several open-source tools into a toy that turns a still photo into a 3D video or Live Photo.
- Principle: depth plus matting plus layered camera moves; parallax between foreground and background gives the flat photo depth. They first intended Gaussian splatting with hand-placed camera keys, then preset several camera moves and entrance animations with bounce, tuned by parameters.
- Step 1, cut out the person with BiRefNet-portrait: better than expected, keeps semi-transparent wisps of hair; very long thin strands still get lost; better than Photoshop's automatic selection.
- Step 2, fill the hole left by the person with FLUX, and outpaint the photo edges a little so the background has room to move; otherwise black edges show when the camera moves.
- Step 3, depth with Depth Anything 3, computed twice: once on the original, once on the clean filled background, so near and far parts move by different amounts.
- Step 4, render with OpenGL or 3DGS. OpenGL: give the renderer the foreground, background and their depth maps, sample pixels per frame from the camera position and composite. 3DGS: place pixels in 3D by depth as Gaussians and draw per frame with gsplat. 3DGS has only 2 preset camera moves; OpenGL has 12 and is more flexible.
- Very photo-dependent: pose and whether the person touches foreground or background decide which move and parameters work; sometimes the result is glitchy, like spinning a prize wheel.
- A friend pointed out similar papers existed in 2020.
- Extra: since person and background are separate, insert two more PNG layers (middle and front) with slide-in bounce, for magazine-cover or graffiti effects.
- Export the video to the phone and convert it to a Live Photo in the album.
- Versus image-to-video: image-to-video is redrawing, so faces easily change, and it is slow, costs credits and is resolution-limited. This local tool doesn't redraw the face, is cheap and fast: after the first matting, fill and depth pass, changing moves or parameters needs no rerun; a new version in just over ten seconds at fastest. Supports original resolution and 60 fps, and 4K Live Photos.
- Possible extension: switch to Gaussian splatting, export the point cloud and hand-key camera moves in other 3D tools.
