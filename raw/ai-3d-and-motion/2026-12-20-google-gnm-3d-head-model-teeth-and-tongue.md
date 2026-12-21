# Google开源3D数字人GNM登顶榜一！能复刻到牙齿和舌头

> Source: https://mp.weixin.qq.com/s/yYekiYmjQ0_xewiCWfYxhw (WeChat article by GH开源捕手)
> Collected: 2026-12-21
> Published: 2026-12-20

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts the wiki cites, paraphrased in English, with names and numbers verbatim.

## Facts

- google/GNM topped a GitHub chart with 3,071 stars at writing. Pitch: earlier good open face models were mostly non-commercial; the writer checked all model cards — code and weights are Apache-2.0, commercial use allowed.
- Released so far: GNM Head (3D parametric head model) and GNM Prediction (monocular fitting suite).
- GNM Head includes skin, eyeballs, teeth and tongue in a dense mesh; 636 维 parameters split into 253 维 identity and 383 维 expression; NumPy, JAX, PyTorch and TensorFlow backends; UDIM texture layout. Weights on Hugging Face and Kaggle, no application needed.
- GNM Prediction: from ordinary monocular video or photos — 2D landmarks, 3D head fitting, OpenXR character-driving parameters; semantic sampler and lightweight presets for mobile and edge devices. No optical motion-capture studio needed.
- Install: Python 3.12+; `git clone https://github.com/google/gnm.git && cd gnm && pip install -e ".[all]"`. Windows pitfall: rendering uses Mitsuba and Dr.Jit on CPU via LLVM; the PyPI wheels lack LLVM-C.dll, install libllvm-c19 (not libllvm19). Video examples need ffmpeg on PATH; or try the official Colab notebook.
- Limits (writer checked repo and model cards, did not run it locally): head only, GNM Body still on the roadmap; models process one cropped face per frame with no temporal smoothing — multi-person video needs your own detector and tracking; the OpenXR converter's 8 gaze channels output 0 and it only supports the v4.0 383-dimension coefficients; evaluation does not cover the full diversity of the global population.
