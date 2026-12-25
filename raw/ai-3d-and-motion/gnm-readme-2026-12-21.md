# GNM (google/GNM): README and GNM Body guide, 2026-12-21 update

> Source: https://github.com/google/GNM (README.md and gnm/shape/README_BODY.md via raw.githubusercontent.com, default branch, last push 2026-12-21)
> Collected: 2026-12-25
> Published: repository created 2026-03-23

> **Note:** Apache-2.0. The root README is snapshotted with image tags dropped, plus the opening of the GNM Body guide. GitHub metadata at collection: 9792 stars, 882 forks, last push 2026-12-21.

---

## README.md

<h1 align="center">GNM: Generative aNthropometric Model and Ecosystem</h1>

<h3 align="center">
  [ <a href="https://google.github.io/GNM/">🌐 Project Webpage</a> ]
</h3>


Welcome to the **GNM Ecosystem** repository. GNM - pronounced as genome
(/ˈdʒiː.noʊm/) in reference to the human genome - strives to be the most
accurate and complete 3D parametric human model.

3D Morphable Models (3DMMs) are widely used across computer vision, computer
graphics, and generative AI for representing human geometry and appearance. GNM
introduces a state-of-the-art family of parametric statistical human models and
its associated perception stack.

Our roadmap includes releasing a comprehensive suite of statistical models
complemented by perception and analysis technology. Our open-source release
currently includes **GNM Shape** (**GNM Head**, our high-fidelity statistical 3D
model of the human head, and a preview of **GNM Body**, our unified 3D model of
the full human body, head, and hands) and **GNM Head Prediction**, our monocular
inference and fitting suite.

The ecosystem is released under the Apache 2.0 permissive license suitable for
both non-commercial and commercial applications.

## News

  - [2026-12-21]: 🧍🏃🧘 We are proud to release a preview of the human body model! Check it out on our [webpage](https://google.github.io/GNM/body/index.html) and start building now with the [GNM Body guide](gnm/shape/README_BODY.md)!
  - [2026-12-17]: ❄️🎄 The GNM Ecosystem keeps growing just in time for the holidays! Say hello to [GNM Prediction](gnm/prediction/README.md), the very first release in our perception stack — explore it and more on our [webpage](https://google.github.io/GNM/)!
  - [2026-07-28]: Official [technical report](https://arxiv.org/abs/2607.23687) for the GNM Head released! 🚀🚀🚀

## GNM Ecosystem Packages

Here we list all the available GNM packages:

| Package | Description | Status | Teaser |
| :---: | :--- | :---: | :---: |

## Repository Structure

```text
gnm/
├── gnm/
│   ├── prediction/         # GNM Head Prediction inference and optimization suite
│   └── shape/              # GNM Shape parametric 3D human model library
├── assets/readme/          # Ecosystem documentation assets
├── docs/                   # Project website (GitHub Pages)
├── conftest.py             # Pytest configuration for parsing absl flags
├── CONTRIBUTING.md         # Contribution guidelines
├── LICENSE                 # Apache 2.0 license
├── pyproject.toml          # Root package build & optional dependency configuration
└── README.md               # Ecosystem overview & installation guide
```

## Installation

### 1. Environment

GNM requires **Python 3.12+** (tested with Python 3.12 and 3.13). Before
installing, create and activate a clean virtual environment using your preferred
tool (e.g. mamba/conda, venv, uv, etc.):

```bash
mamba create -n gnm python=3.12
mamba activate gnm
```

### 2. Runtime Prerequisites (LLVM and `ffmpeg`)

GNM Prediction uses Mitsuba for 3D mesh and avatar rendering
(`GNMMeshVisualizer`, `GNMStudioVisualizer`, `OpenXRAvatarVisualizer`, and the
GMR and Fitter examples). By default, Mitsuba runs on Dr.Jit's `llvm_ad_rgb` CPU
backend, which requires LLVM (unless you pass `device=RenderDevice.GPU` on an
NVIDIA CUDA GPU):

*   **Linux:** Nothing special is usually needed; system LLVM (e.g., from
    graphics/Mesa packages) is typically picked up automatically. On minimal or
    headless containers without LLVM, install a packaged LLVM >= 15 (such as
    `sudo apt-get install libllvm18`).
*   **macOS:** Install Homebrew LLVM and point `DRJIT_LIBLLVM_PATH` to
    `libLLVM.dylib`:

    ```bash
    brew install llvm
    export DRJIT_LIBLLVM_PATH="$(brew --prefix llvm)/lib/libLLVM.dylib"
    ```

*   **Windows:** The PyPI `drjit`/`mitsuba` wheels do not bundle `LLVM-C.dll`.
    Install `libllvm-c19` via `mamba`/`conda` (`conda-forge` packages
    `LLVM-C.dll` in `libllvm-c19`, not `libllvm19`, and places it on `PATH` by
    default):

    ```powershell
    mamba install -n gnm -c conda-forge libllvm-c19
    ```

    If needed, set
    `$env:DRJIT_LIBLLVM_PATH = "<env_path>\Library\bin\LLVM-C.dll"`.
    Alternatively, use the official Windows LLVM installer
    (`winget install -e --id LLVM.LLVM`) and set
    `$env:DRJIT_LIBLLVM_PATH = "C:\Program Files\LLVM\bin\LLVM-C.dll"`.
*   **Video I/O:** The video examples use `mediapy`, which requires `ffmpeg` on
    `PATH` (e.g., `brew install ffmpeg` on macOS, `sudo apt-get install ffmpeg`
    on Ubuntu/Debian, or `mamba install -n gnm -c conda-forge ffmpeg` on
    Windows).
*   **Kaggle downloads (optional):** Loading checkpoints with
    `GNMRemoteSource.KAGGLE` requires `pip install kagglehub`.

### 3. Install GNM

Install the full ecosystem using the commands below. If you prefer to install
the independent ecosystem components, please see instructions on their
designated README pages.

```bash
git clone https://github.com/google/gnm.git
cd gnm
pip install -e ".[all]"
```

## Citation
If you use any part of the GNM Ecosystem in your work, please consider citing
the corresponding package. Relevant bibtex entries are listed below as well as
within the individual packages.

**GNM Head**

```bibtex
@article{ploumpis2026gnmhead,
  title={GNM Head: A Generative aNthropometric Model of the human head},
  author={Ploumpis, S. and Bednarik, J. and Zoss, G. and Guseinov, R. and Prasso, L. and Chandran, P. and Boyne, O. and Choutas, V. and Bolkart, T. and Wang, D. and Chai, M. and Qiu, D. and Winberg, S. and Rainer, G. and Bridgeman, L. and Helminger, L. and Collins, E. and Vicini, D. and Riviere, J. and Boetzel, Y. and Koumis, A. and Moschoglou, S. and Busch, J. and Herrera, C. and Still, J. and Ysebert, S. and Lincoln, P. and Escolano, S. O. and Rhemann, C. and Wood, E. and Beeler, T. and Zafeiriou, S.},
  year={2026},
  eprint={2607.23687},
  archivePrefix={arXiv},
  url={https://arxiv.org/abs/2607.23687},
}
```

## Contributing
We'd love to accept your patches and contributions to this project! See
[CONTRIBUTING.md](CONTRIBUTING.md) for more information on how to get started
and how we handle external contributions.

## License
This project is licensed under the Apache License, Version 2.0. See the
[LICENSE](LICENSE) file for details.

---

## gnm/shape/README_BODY.md (opening)

# GNM Body: Generative aNthropometric Model of the Human Body

**License:** [Apache 2.0](https://github.com/google/gnm/blob/main/LICENSE) • **Python:** [3.12+](https://github.com/google/gnm/blob/main/pyproject.toml) • **Webpage:** [google.github.io/GNM/body](https://google.github.io/GNM/body/index.html) • **Package:** [GNM Shape](README.md)

**GNM Body** is an initial, purely linear, differentiable 3D parametric model of
the full human body, head/face, and hands in one unified rig, extending
[GNM Head](README_HEAD.md). This initial release ships without trained pose
correctives (zero neural layers): it combines decoupled PCA identity bases, full
GNM Head facial expressions, bone-aligned 64-joint articulation, and an 88-joint
procedural swing-twist deformation rig across **NumPy**, **JAX**, **PyTorch**,
and **TensorFlow** under the **Apache 2.0** license.

<p align="center">
</p>

## Key Features

*   **Unified Body, Head & Hands Mesh:** Single 37,105-vertex (37,000-quad / 74,000-triangle) topology covering the full body skin, hands, eyeballs, teeth/gums, and tongue.
*   **Decoupled Identity (352 dims):** Separates 61 bone-aligned skeletal scale modes from 291 fixed-skeleton surface and part modes (body, face, teeth, hand, and eyeball).
*   **Correlated & Per-Bone Skeletal Control:** Includes a 61 × 61 linear
    mapping (`skeletal_pca_mapping`) from standard normal samples to correlated
    per-bone axial length scale deltas (`0.0` = template length, `+1.0` =
    doubled, `-1.0` = zero), so limbs scale together consistently with human
    proportions. Individual bone lengths can also be edited directly using the
    marginal per-bone 1σ scale `np.linalg.norm(gnm.skeletal_pca_mapping, axis=0)`.
*   **Facial Expressions (383 dims):** Shares GNM Head's 383-dimensional facial expression space for controlling eyes, lower face, tongue, and pupils.
*   **Articulated Body Pose (195 DoFs):** Pairs 64 bone-aligned control joints with 24 procedural limb twist helper joints to prevent LBS candy-wrapper collapse without pose correctives.
*   **Multi-Framework & Permissive:** Native **NumPy**, **JAX**, **PyTorch**, and **TensorFlow** backends under **Apache 2.0**.

## Quick Start

See the [GNM Shape README](README.md#installation-instructions) or
[root README](https://github.com/google/gnm/blob/main/README.md#installation)
for installation instructions.

### Loading and Evaluating the Model

Model weights download automatically on first use from public CDNs (Hugging Face
Hub / Kaggle Models) and cache in `~/.cache/gnm/models/`.

