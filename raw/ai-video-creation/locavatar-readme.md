# LocAvatar (locraftapp/locavatar README, benchmarks, notices and licence)

> Source: https://github.com/locraftapp/locavatar
> Collected: 2026-12-12
> Published: Unknown

## Repository metadata (GitHub search API and git clone, as of collection)

- Repository: locraftapp/locavatar
- Description: Real-time local AI avatars, powered by Vidu S3. Runs on your device. Supports Linux, Windows, and macOS.
- Stars: 127
- Created: 2026-12-09
- Last pushed: 2026-12-12
- License (GitHub detection): NOASSERTION; LICENSE file is the Vidu S3 Community Model License Agreement
- Latest commit on main: 777efaa6ae8b7eba3ed7fcf4032f2ca1411c955f, 2026-12-11 (2026-12-11T16:06:43+08:00)
- Remote branches: amd, app, h3, main, multigpu
- Source files on main by extension: 15 cpp, 17 cu, 9 cuh, 60 h, 107 hpp, 5 py, 1 rs, 1 ts, 2 tsx
- Python web bridge (apps/web/server): vidu_live.py, vidu_live_asr.py, vidu_live_llm.py, vidu_live_portrait.py, vidu_live_tts.py (2414 lines in total)
- Native engine build (engines/nvidia/vidu-s3/CMakeLists.txt) links LibTorch components torch_cpu, torch_cuda, c10, c10_cuda via LOCAVATAR_LIBTORCH_ROOT

## README.md

<div align="center">

# LocAvatar

**Real-Time Local Interactive AI Avatars Powered by Vidu S3**

[![Product](https://img.shields.io/badge/Website-locraft.app%2Flocavatar-087db7.svg)](https://locraft.app/locavatar/)
[![Platform](https://img.shields.io/badge/Platform-Linux%20(CUDA)-blue.svg)](docs/LINUX_NVIDIA.md)
[![Windows](https://img.shields.io/badge/Windows-Coming%20Soon-lightgrey.svg)](docs/ARCHITECTURE.md)
[![macOS](https://img.shields.io/badge/macOS-Coming%20Soon-lightgrey.svg)](docs/ARCHITECTURE.md)
[![Models](https://img.shields.io/badge/HuggingFace-vidu--s3--avatar--mini--int4-yellow.svg)](https://huggingface.co/locraftapp/vidu-s3-avatar-mini-int4)
[![License](https://img.shields.io/badge/License-Vidu%20S3%20Community-green.svg)](LICENSE)

**English** | [简体中文](README.zh-CN.md)

</div>

---

## Why LocAvatar?

Running interactive, lip-synced video avatars typically depends on cloud GPU clusters, incurring high streaming costs, unpredictable network latency, and privacy concerns. **LocAvatar** brings the entire real-time voice-to-video avatar stack onto a single local GPU:

- **100% Local & Privacy-Preserving**: Speech detection (Silero VAD), speech recognition (SenseVoice-Small-INT8), speech synthesis (MOSS-TTS-Nano-100M), video generation (Vidu S3 Avatar Mini INT4), and 2×/4× super-resolution (NanoVSR) all run locally.
- **Above Real-Time Generation**: Native C++20/CUDA inference reaches **40.66 fps** (1.69× real time) at **768×1280** (`384×640` base + 2× NanoVSR) on RTX 5090, and **24.39 fps** at **576×960** (`288×480` base + 2× NanoVSR) on RTX 4090.
- **Custom Portraits & Any Aspect Ratio**: Upload any portrait image, pick a short-side resolution (`288×2` up to `768`), and automatically fit to the engine's 32-pixel grid via center crop or mirrored blurred padding.
- **Flexible Dialogue**: Works out of the box with zero-config built-in replies, or connect multiple OpenAI-compatible Chat Completions LLMs directly from the Web UI.

---

## Live Demo

<p align="center">
  <a href="https://files.locraft.app/locavatar/demo-en.mp4">
    <img src="docs/images/demo-en.png" alt="Play the English LocAvatar demo" width="880" />
  </a>
</p>

[▶ Play the English demo (26 s)](https://files.locraft.app/locavatar/demo-en.mp4)

---

## Performance

All video throughput numbers are measured with `vidu_generate --benchmark` (5 s driving audio, 120 frames at 24 fps, seed 42). See [docs/BENCHMARKS.md](docs/BENCHMARKS.md) for full methodology and reproducibility commands.

### RTX 5090 (`sm_120`, 384×640 → 768×1280 w/ 2× NanoVSR)

| Configuration | Warm Time (5 s clip) | Throughput | Speedup |
| --- | ---: | ---: | ---: |
| Baseline (BF16 projection cache) | 6.99 s | 17.17 fps | 1.00× |
| **MXFP8 caches + SageAttention + fused kernels** | **2.95 s** | **40.66 fps** | **2.37×** |
| + `VIDU_FAST_CUDNN=1` (non-deterministic) | 2.85 s | 42.19 fps | 2.46× |

### RTX 5090 Throughput by Resolution

| Base Size | Base FPS (Real-time) | With 2× NanoVSR | Output Size | 2× Real-time |
| --- | ---: | ---: | --- | ---: |
| `384×640` | — | **40.66 fps** | `768×1280` | **1.69×** |
| `480×800` | 33.09 fps (1.38×) | **26.99 fps** | `960×1600` | **1.12×** |
| `512×864` | 27.47 fps (1.14×) | 22.90 fps | `1024×1728` | 0.95× |
| `640×1056` | 17.66 fps (0.74×) | 14.67 fps | `1280×2112` | 0.61× |
| `768×1280` | 11.45 fps (0.48×) | 9.68 fps | `1536×2560` | 0.40× |

```mermaid
xychart-beta
    title "RTX 5090 Throughput by Base Size (FPS, 24 FPS = Real-Time)"
    x-axis ["384x640 (2x)", "480x800 (2x)", "512x864 (2x)", "640x1056 (2x)", "768x1280 (2x)"]
    y-axis "FPS" 0 --> 45
    bar [40.66, 26.99, 22.90, 14.67, 9.68]
```

### RTX 4090 (`sm_89`, 288×480 → 576×960 w/ 2× NanoVSR)

| Configuration | Warm Time (5 s clip) | Throughput |
| --- | ---: | ---: |
| Before optimization | 5.69 s | 21.10 fps |
| BF16 projection cache + fused kernels + channels-last VAE | **4.92 s** | **24.39 fps** |
| + `--sage-attention all` | **4.85 s** | **24.72 fps** |

### Weight Footprint, NVFP4 (Blackwell) & Persistent Weight Cache

| Format / Mode | Backbone | Refiner | Combined | Cold Load → Warm Cache Load | Notes |
| --- | ---: | ---: | ---: | :---: | :--- |
| Original (`int4` + `int8`) | 16.00 GiB | 15.60 GiB | 31.60 GiB | ~31 s + ~29 s (no cache) | Includes 15.2 GiB of AdaLN `modulate_proj` weights folded at load time |
| **Packed + `--weight-cache`** (RTX 4090) | **6.90 GiB** | **9.60 GiB** | **16.50 GiB** | **`2.25 s` + `2.48 s`** (**12–20× faster**) | Bit-exact output (`PSNR = inf` vs uncached); folds AdaLN & pre-packs weights |
| **Blackwell NVFP4** (`sm_120`, cuBLAS 12.8+) | **7.46 GiB** | **5.17 GiB** | **12.63 GiB** | Auto-loads pre-exported `*_nvfp4.safetensors` | 60% smaller; both models + VAE + MOSS-TTS fit simultaneously in 32 GB RTX 5090 (100% byte-exact E2M1/`SWIZZLE_32_4_4` verified; RTX 5090 GEMM FPS benchmark pending) |

### RTX 2080 Ti (`sm_75`, `multigpu` branch)

| Setup | Base → Output | Clip | Warm / Stage Time | Throughput |
| --- | --- | --- | --- | ---: |
| **4× RTX 2080 Ti (`--pipeline`)** | `288×480` → `576×960` (2×) | 5 s (120 f) | `pipeline_4gpu` **6.52 s** / total **7.42 s** | **16.17 fps** |
| **4× RTX 2080 Ti (`--no-pipeline`)** | `288×480` → `576×960` (2×) | 5 s (120 f) | total 25.56 s | 4.69 fps |
| **1× RTX 2080 Ti (offline max)** | `384×640` → `768×1280` (2×) | 1 s (24 f) | Backbone 2.73 s / Refiner 323.74 s | offline |

### Speech Pipeline (RTX 5090)

- **ASR (`SenseVoice-Small-INT8`, ONNX CPU 4 threads)**: **71.4 ms** for 4.8 s audio (~67× real time, bilingual `zh`/`en`).
- **TTS (`MOSS-TTS-Nano-100M`, ONNX CUDA EP)**: **~4.5× real time** (2.24 s audio in 0.50 s; 6.96 s audio in 1.58 s; native 48 kHz stereo output).

---

## Platform Support

| Platform | Backend | Status |
| --- | --- | --- |
| **Linux** | NVIDIA CUDA (`sm_75` / `sm_89` / `sm_120`) | **Supported** (CLI, Web Demo, & Multi-GPU) |
| **Windows** | NVIDIA CUDA / AMD | *Coming Soon* |
| **macOS** | Apple Silicon (MLX) | *Coming Soon* |

### TODO

- [x] Multi-GPU support (`--pipeline` 2-GPU & 4-GPU concurrent modes + `2/3/4/8`-GPU layer sharding; 4× RTX 2080 Ti verified, 2-GPU & 3090/4090/5090 code-ready pending verification)
- [x] Blackwell NVFP4 (`E2M1` + `1×16` UE4M3 `SWIZZLE_32_4_4`) backend & pre-exported weights (`12.63 GiB` total) + persistent weight cache (`--weight-cache`)
- [ ] Windows desktop app
- [ ] macOS desktop app

---

## Getting Started

### 1. Download Models

Download the unified model bundle from Hugging Face ([`locraftapp/vidu-s3-avatar-mini-int4`](https://huggingface.co/locraftapp/vidu-s3-avatar-mini-int4)), which includes Vidu S3 Avatar Mini (`diffusion_models`, `vae`, `text_encoders`, `audio_encoders`, `upscale_models`), pre-exported Blackwell NVFP4 weights (`diffusion_models/*_nvfp4.safetensors`, `12.63 GiB`), and `tts/`, `asr/`, `vad/`:

```bash
hf download locraftapp/vidu-s3-avatar-mini-int4 --local-dir models/avatar-mini-int4

# Optional: skip the 12.63 GiB Blackwell NVFP4 weights on non-Blackwell GPUs (RTX 4090 / 3090 / 2080 Ti)
hf download locraftapp/vidu-s3-avatar-mini-int4 --local-dir models/avatar-mini-int4 \
  --exclude "diffusion_models/*_nvfp4.*"
```

---

### 2. Pure CLI Runtime (Build & Run)

#### Prerequisites (Ubuntu / Linux)
- CUDA Toolkit (`12.1+` for RTX 4090, `12.8+` for RTX 5090)
- CMake `3.25+`, C++20 compiler, Rust & Cargo, `build-essential`, `libssl-dev`, `ffmpeg` / `ffprobe`
- Python `3.10+` with CUDA-enabled PyTorch `2.8.0` (provides LibTorch & cuDNN headers/libs)

#### Build

```bash
cuda_arch=120 # use 89 for RTX 4090
cuda_root=/usr/local/cuda-12.8
build="$PWD/build-sm$cuda_arch"
models="$PWD/models/avatar-mini-int4"

python3 -m venv .venv
.venv/bin/python -m pip install 'torch==2.8.0' --index-url https://download.pytorch.org/whl/cu128

torch_root=$(.venv/bin/python -c 'import torch; from pathlib import Path; print(Path(torch.__file__).parent)')
cudnn_root="$torch_root/../nvidia/cudnn"

cmake -S . -B "$build" -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CUDA_COMPILER="$cuda_root/bin/nvcc" -DCUDAToolkit_ROOT="$cuda_root" \
  -DCMAKE_CUDA_ARCHITECTURES="$cuda_arch" \
  -DLOCAVATAR_LIBTORCH_ROOT="$torch_root" -DLOCAVATAR_CUDNN_ROOT="$cudnn_root"
cmake --build "$build" -j 4
```

#### Run CLI Generation

```bash
nv="$torch_root/../nvidia"
export LD_LIBRARY_PATH="$nv/cudnn/lib:$nv/cuda_nvrtc/lib:$nv/nvjitlink/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export OMP_NUM_THREADS=12 PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True

# Inspect model bundle
"$build/bin/vidu_validate" "$models" inspect

# Generate 5s 768x1280 (384x640 + 2x NanoVSR) video on RTX 5090 (MXFP8)
"$build/bin/vidu_generate" \
  --model-root "$models" --avatar-size 384 640 \
  --image assets/demo/avatar_example_image.png \
  --audio assets/demo/avatar_example_audio.wav \
  --prompt-file assets/demo/avatar_example_prompt.json \
  --duration 5 --exact-duration --seed 42 --cpu-threads 12 --benchmark \
  --cache-backbone-mxfp8 --cache-refiner-mxfp8 --cache-text-bf16 --sage-attention all \
  --nanovsr "$models/upscale_models/nanovsr_644k_x4.safetensors" --upscale 2 \
  --output output.mp4

# Optional: Blackwell NVFP4 mode on RTX 5090 (CUDA 12.8+, auto-loads pre-exported *_nvfp4.safetensors)
"$build/bin/vidu_generate" \
  --model-root "$models" --avatar-size 384 640 \
  --image assets/demo/avatar_example_image.png \
  --audio assets/demo/avatar_example_audio.wav \
  --prompt-file assets/demo/avatar_example_prompt.json \
  --duration 5 --exact-duration --seed 42 --cpu-threads 12 --benchmark \
  --cache-backbone-nvfp4 --cache-refiner-nvfp4 --sage-attention all \
  --nanovsr "$models/upscale_models/nanovsr_644k_x4.safetensors" --upscale 2 \
  --output output-nvfp4.mp4
```

> - **RTX 4090 (`sm_89`)**: replace `--cache-backbone-mxfp8 --cache-refiner-mxfp8` with `--cache-backbone-bf16` and use `--avatar-size 288 480`.
> - **Fast warm reloads (`--weight-cache`)**: pass `--weight-cache /path/to/fast-ssd` (or set `LOCAVATAR_WEIGHT_CACHE`) to persist folded AdaLN & packed weights on local SSD/NVMe, cutting Backbone + Refiner load time from ~60 s down to ~4.7 s (`PSNR = inf` bit-exact parity).
> - **Manual NVFP4 export & verification**: run `"$build/bin/vidu_validate" "$models" export-nvfp4 "$out_dir"` to export NVFP4 safetensors from `avatar-mini-int4`, or `"$build/bin/vidu_validate" --nvfp4-selftest` / `--probe` to check GPU capability.

#### Multi-GPU & Single RTX 2080 Ti (`sm_75`, `multigpu` branch)

- **2-GPU concurrent pipeline (`--pipeline` on 2 GPUs, or `LOCAVATAR_PIPELINE_GPUS=2`)**: keeps Backbone resident on GPU `0` and Refiner + VAE + NanoVSR on GPU `1` with overlapped streaming (ideal for 2× RTX 3090 / 4090 / 5090; eliminates per-turn Unified Memory swapping).
- **4× RTX 2080 Ti (`--pipeline`, 4-GPU concurrent)**: auto-enabled on `>= 4` GPUs with `< 20 GiB` VRAM (GPUs `0,1` Backbone, `2,3` Refiner + VAE/NanoVSR); on 4× 3090/4090/5090 (`>= 24 GB`), pass `--pipeline` explicitly:
  ```bash
  "$build/bin/vidu_generate" --model-root "$models" --avatar-size 288 480 \
    --image assets/demo/avatar_example_image.png --audio assets/demo/avatar_example_audio.wav \
    --prompt-file assets/demo/avatar_example_prompt.json --duration 5 --exact-duration \
    --fast-math --pipeline --seed 42 --benchmark \
    --nanovsr "$models/upscale_models/nanovsr_644k_x4.safetensors" --upscale 2 --output output.mp4
  ```
- **2, 3, 4, or 8 GPUs (layer-sharded sequential)**: pass `--no-pipeline` and set `LOCAVATAR_BACKBONE_DEVICES` / `LOCAVATAR_REFINER_DEVICES` (e.g. `0,1` or `0..7`; required on `>= 24 GB` cards which otherwise default to GPU `0`). On 8-GPU hosts, `--pipeline` uses GPUs `0..3` only (launch a second process with `CUDA_VISIBLE_DEVICES=4,5,6,7` for data parallelism).
- **Single RTX 2080 Ti (11 GB, offline)**: supports up to **`384×640` + 2× NanoVSR (`768×1280`)** via automatic Unified Memory (`CudaWeightSet`) for the 16.7 GB INT8 Refiner:
  ```bash
  CUDA_VISIBLE_DEVICES=0 "$build/bin/vidu_generate" --model-root "$models" --avatar-size 384 640 \
    --image assets/demo/avatar_example_image.png --audio assets/demo/avatar_example_audio.wav \
    --prompt-file assets/demo/avatar_example_prompt.json --duration 1 --exact-duration \
    --fast-math --no-pipeline --seed 42 \
    --nanovsr "$models/upscale_models/nanovsr_644k_x4.safetensors" --upscale 2 --output output-1gpu.mp4
  ```

See [docs/LINUX_NVIDIA.md](docs/LINUX_NVIDIA.md#multi-gpu-configuration-multigpu-branch) for the full multi-GPU matrix.

---

### 3. Web Demo (Setup & Run)

#### Install Web & Voice Dependencies

```bash
# Install Python bridge dependencies (ensure onnxruntime-gpu is used, not CPU onnxruntime)
.venv/bin/python -m pip install -r apps/web/server/vidu_live_requirements.txt

# Build React frontend (Node.js 22+)
(cd apps/web && npm ci && npm run build)
```

#### Launch

Use [apps/web/run-demo.sh](apps/web/run-demo.sh) (it automatically adds all `nvidia/*/lib` directories from the venv to `LD_LIBRARY_PATH` so `onnxruntime-gpu` finds `libcufft.so.11` and runs TTS on CUDA):

```bash
ENGINE="$build/bin/vidu_generate" MODELS="$models" VENV="$PWD/.venv" \
  apps/web/run-demo.sh --host 0.0.0.0 --port 8894
# Optional: pass --weight-cache /path/to/fast-ssd for ~5 s warm model reload, or --size 288x2|384x2|480x2
```

- **Auto GPU profile**: `vidu_live.py` automatically probes the local GPU via `vidu_validate --probe` to select MXFP8 + `480x2` on `>= 28 GiB` Blackwell, BF16 backbone cache + `288x2` on `>= 20 GiB` Ada/Ampere (RTX 4090/3090), or `--fast-math` + `288x2` on Turing/low-VRAM cards.

- **Local access**: Open `http://localhost:8894`
- **Remote HTTPS proxy**: Pass `--allowed-origin https://your-proxy.example.com:port` to switch the media bridge from WebRTC to WebSocket so microphone permissions and media work over HTTPS proxies.

#### Voice Cloning (Web UI & CLI)

In the Web UI, click **Clone Voice** next to the **Voice** selector to upload or record a 1–15 s clean speech clip (clips longer than 15 s are automatically trimmed), test it with custom text, name it, and activate it immediately without restarting the video worker.

You can also clone and load voices from the command line using `apps/web/server/vidu_live_tts.py`:

```bash
# 1. Clone a reference clip (auto-trimmed to 15 s), save voice JSON, and synthesize a test WAV
.venv/bin/python apps/web/server/vidu_live_tts.py \
  --moss "$models/tts/moss-tts-nano-onnx" \
  --clone reference.wav --name "My Voice" \
  --save-voice runs/web/voices/my-voice.json \
  --text "Hello, this is my cloned voice." \
  --output cloned_test.wav

# 2. Load a saved cloned voice JSON from the CLI to synthesize more speech
.venv/bin/python apps/web/server/vidu_live_tts.py \
  --moss "$models/tts/moss-tts-nano-onnx" \
  --voice-file runs/web/voices/my-voice.json \
  --text "Testing the saved cloned voice." \
  --output cloned_again.wav
```

Any `*.json` voice file saved in `$WORK/voices/` (default `runs/web/voices/`) is automatically loaded into the Web UI voice selector on startup.

---

## Optimization Details

1. **MXFP8 Projection Caches & SageAttention (Blackwell / RTX 5090)**: Caches quantized MXFP8 weights for both the Vidu backbone and Refiner (`--cache-backbone-mxfp8`, `--cache-refiner-mxfp8`) together with `--sage-attention all` and fused CUDA kernels, lifting `384×640` + `2× NanoVSR` from `17.17 fps` to `40.66 fps` (2.37×).
2. **Channels-Last LightVAE & Fused H3 Convolutions**: Eliminates layout transposes inside the LightVAE decoder and fuses causal H3 convolution stages.
3. **NanoVSR Integer 2× Weight Folding**: Folds the 2× downsampling directly into the final pixel-shuffle convolution weights of the ×4 NanoVSR network, processing in strip tiles to minimize peak VRAM.
4. **BF16 Cache Fallback (Ada / RTX 4090)**: Uses `--cache-backbone-bf16` + `--sage-attention all` to clear 24 fps real-time generation (`24.72 fps`) at `288×480` → `576×960` within 24 GB VRAM.
5. **Blackwell NVFP4 (`E2M1` + `1×16` UE4M3 `SWIZZLE_32_4_4`)**: Packs Backbone (`7.46 GiB`) and Refiner (`5.17 GiB`) into `12.63 GiB` total (-60% vs INT4+INT8) with pre-folded AdaLN tables and native Blackwell cuBLASLt 12.8+ `CUDA_R_4F_E2M1` GEMM (`--cache-backbone-nvfp4`, `--cache-refiner-nvfp4`), automatically loading pre-exported `diffusion_models/*_nvfp4.safetensors` when present.
6. **Persistent Weight Cache & Fast NanoVSR First Pass**: `--weight-cache` caches folded AdaLN & packed weights to local SSD (cutting Backbone + Refiner load from ~60 s to ~4.7 s with bit-exact parity), while heuristic-first cuDNN selection + `N=1` feature extraction reduces NanoVSR's first-pass compile time from `24.1 s` to `5.5 s` with zero warm-speed regression.

---

## Real-Time Pipeline & Engineering Highlights

```mermaid
flowchart LR
    Browser[Browser Mic & UI] -->|WebRTC / WebSocket| Bridge[Python Media Bridge]
    Bridge --> VAD[Silero VAD 0.4s Endpoint]
    VAD --> ASR[SenseVoice-Small-INT8]
    ASR --> LLM[Built-in or Speculative LLM]
    LLM --> TTS[MOSS-TTS-Nano CUDA]
    TTS -->|48kHz Stereo WAV| Worker[vidu_generate --live-worker]
    Worker -->|0.5s RGB+PCM Windows| Bridge
    Bridge -->|5-Frame Crossfade| Browser
```

Key real-time engineering problems solved in `locavatar`:

- **Instant Barge-In & Cooperative Cancellation**: Speaking while the avatar is replying sends `{"cancel": id}` over stdin to `vidu_generate`, stopping the in-flight render at the next 0.5 s window boundary without desynchronizing stdin/stdout or deleting temporary driving WAV files prematurely.
- **Fast Voice Switching Without Restarting the Engine**: Switching TTS voices keeps the `vidu_generate` worker and idle motion loop resident in VRAM, re-rendering only the introductions (~17 s) instead of restarting CUDA/TRT warmup (~110 s+).
- **Non-Blocking Warmup**: After applying a new portrait or resolution, the server reaches `ready` right after generating the idle loop and introductions, while common quick replies and acknowledgements warm up in the background whenever no conversation is active.
- **ORT CUDA EP Library Discovery**: `run-demo.sh` exports every `nvidia/*/lib` directory in the venv to `LD_LIBRARY_PATH`, preventing `onnxruntime-gpu` from silently falling back to CPU when `libcufft.so.11` is not on the system linker path.

---

## References & Credits

- **Vidu S3**: [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3)
- **MOSS-TTS-Nano-100M**: [OpenMOSS-Team/MOSS-TTS-Nano-100M](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-Nano-100M)
- **SenseVoice-Small**: [FunAudioLLM/SenseVoice](https://github.com/FunAudioLLM/SenseVoice)
- **Silero VAD**: [snakers4/silero-vad](https://github.com/snakers4/silero-vad) (MIT)
- **Wan2.2 VAE / LightVAE**: [Wan-AI/Wan2.2-TI2V-5B](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B) (Apache-2.0)
- **T5Gemma**: [google/t5gemma-9b-9b-prefixlm-it](https://huggingface.co/google/t5gemma-9b-9b-prefixlm-it)
- **wav2vec2-base-960h**: [facebook/wav2vec2-base-960h](https://huggingface.co/facebook/wav2vec2-base-960h) (Apache-2.0)

---

## License

This product is based on Vidu S3.

LocAvatar is distributed under the [Vidu S3 Community Model License Agreement](LICENSE), which includes the Acceptable Use Policy. See the [third-party notices](THIRD_PARTY_NOTICES.md) and [NOTICE](NOTICE) for the terms and attributions that apply to the bundled code and the model components.

---

## Community

<p>
  <img src="assets/demo/locavatar%E4%BA%A4%E6%B5%81%E7%BE%A4.png" width="200" alt="Scan to join the LocAvatar WeChat community group" />
</p>


## docs/BENCHMARKS.md

# Performance

All throughput rows use the Vidu S3 sample portrait, audio and prompt timeline, seed 42, 120 delivery frames at 24 fps, and five seconds of driving audio. The prompt switches at 3.0 seconds. Warm inference is the sum of timed second passes while each stage still has its weights loaded. Cold model load, MP4 encode and probe, and WebRTC latency use their own timers.

## RTX 4090

The historical comparison uses the same Avatar Mini weights with GPU text and audio conditioning. The reference is Vidu S3's Python path with PyTorch 2.8.0 `cu126` and BF16 SDPA, plus the INT4 bundle loader and timing instrumentation from reference revision `30c569b`. The aligned native release measurements were collected before the standalone extraction.

| Output | Native warm | Vidu S3 Python warm | Native weight load | Native mux and probe | FFmpeg SSIM | PSNR |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 384×640 | 10.47 s | 10.14 s | 76.95 s | 2.65 s | 0.9852 | 42.83 dB |
| 480×800 | 14.65 s | 14.21 s | 85.63 s | 3.08 s | 0.9837 | 42.35 dB |
| 768×1280 | 41.14 s | 39.73 s | 76.53 s | 6.66 s | 0.9857 | 43.70 dB |

The aligned runs passed full decode and matched the reference audio after decoding to PCM. SSIM and PSNR measure frame similarity. A dedicated lip-sync score and additional driving inputs are pending. The table captures the historical aligned profile. It can serve as a baseline when comparing the current CLI against the reference with the commands below.

| Optimized 288×480 input | Output | Native warm | Throughput |
| --- | --- | ---: | ---: |
| Published base run | 288×480 | 4.98 s | 24.10 fps |
| Published NanoVSR 2× run | 576×960 | 5.69 s | 21.10 fps |
| Published NanoVSR 4× run | 1152×1920 | 5.71 s | 21.01 fps |
| Standalone NanoVSR 2× smoke test | 576×960 | 5.54 s | 21.66 fps |

The 384×640 optimization work was then measured here at the size the live bridge uses, a 288×480 base with NanoVSR 2×. MXFP8 needs Blackwell, so `--cache-backbone-mxfp8` and `--cache-refiner-mxfp8` abort on this card and the remaining gain comes from the channels-last VAE, NanoVSR strip tiling and the fused kernels.

| Configuration on the 288×480 base | Warm | Throughput |
| --- | ---: | ---: |
| Before the optimization work | 5.69 s | 21.10 fps |
| After it, BF16 projection cache | 4.92 s | 24.39 fps |
| The same plus `--sage-attention all` | 4.87 s | 24.66 fps |
| The same plus `--cache-refiner-bf16` | 5.05 s | 23.77 fps |

That is 1.16× here against 2.37× on the RTX 5090, where MXFP8 carries most of the difference. SageAttention and a BF16 Refiner cache land within run-to-run noise on this card, so the bridge keeps `--cache-backbone-bf16` alone. Warm time splits 2.13 s backbone, 1.78 s Refiner, 0.39 s NanoVSR and 0.24 s LightVAE decode, and 24.39 fps clears the 24 fps delivery rate for the first time.

Standalone CLI verification used the system FFmpeg and took 94.62 s total with `--benchmark`. It spent 72.90 s in model load calls and 6.95 s in MP4 mux and probe. The warm stages took 0.18 s for text, 0.09 s for audio, 0.02 s for initial portrait conditioning, 2.06 s for backbone, 2.50 s for Refiner and decode with feedback, and 0.70 s for NanoVSR. `--benchmark` runs stages twice, so the command wall time includes both passes. The emitted MP4 passed full decode at 576×960, 120 frames, 24 fps, and 5.000 s of 48 kHz audio.

In an earlier Chromium WebRTC test with the previous speech recognizer, the worker generated a 96-frame reply to “Who are you?” with live audio and video tracks. The first window arrived in 4.31 s and generation took 7.48 s. The interval from the last detected speech to scheduled server playout was 7.16 s. Playback began with 49 frames generated and held zero frames waiting for later windows. These values are from one synthetic microphone fixture and give a reproducible interaction scenario with the bundled portrait.

### Conversation latency

The live bridge was then measured over its WebSocket path with a synthetic microphone that speaks pre-rendered Mandarin into the session. The interval runs from the last detected speech to scheduled server playout. A reply the warmup already rendered plays from memory. Otherwise a pre-rendered acknowledgement answers first while the reply generates, and playback starts on the first media window rather than waiting for half the reply.

| Reply | First reaction | Reply audio | Frames buffered at start | Held frames |
| --- | ---: | ---: | ---: | ---: |
| Pre-rendered | 0.69 s | 0.69 s | 84 of 84 | 0 |
| Generated | 0.81 s | 4.83 s | 13 of 60 | 0 |

Generated replies spent 3.1–3.9 s in the worker's first window. Later windows arrived every 0.36–0.41 s against a 0.5 s media window, so generation outpaced playback once it began. Interrupting a reply mid-render cancelled it within 1 s and restored the backbone weights in 1.25 s.

After the optimization work the later windows arrive every 0.32–0.42 s and a 72-frame reply renders in 5.54 s instead of 5.99 s. The first window is unchanged at around 3.5 s: it waits for the backbone to run the whole clip and for the Refiner weights to reach the GPU, neither of which the kernel work addresses. Shortening it wants the two weight sets resident at once, which does not fit in 24 GB. With a hosted reasoning model answering in 5–8 s, the provider now costs more than the picture does.

## RTX 5090

Measure on a machine set up with the [RTX 5090 build profile](LINUX_NVIDIA.md). Capture the CUDA toolkit, driver, LibTorch and cuDNN versions with each result. Use the same checkpoint bundle, precision settings, sample files, seed, and FFmpeg binary for both engines. Run the applications serially on an otherwise idle GPU. Save the JSON for each output and record at least three runs per size to report a median.

The rows below are from driver 595.84, LibTorch 2.8.0 `cu128`, cuDNN 9.10.2, `sm_120` Release build, with the INT4 Avatar Mini bundle. The output is 768×1280 from a 384×640 base with NanoVSR 2×, 120 frames at 24 fps.

| Configuration | Warm | Throughput | Reproducible |
| --- | ---: | ---: | --- |
| Baseline, BF16 projection cache | 6.99 s | 17.17 fps | byte-identical |
| MXFP8 caches, SageAttention, fused kernels | 2.95 s | 40.66 fps | SSIM to 5 decimals |
| The same with `VIDU_FAST_CUDNN=1` | 2.85 s | 42.19 fps | no |

The optimized row is 2.37× the baseline and 1.69× real time. It spends 33.4% of warm time in the Refiner, 31.1% in the backbone, 16.5% in NanoVSR and 10.2% in LightVAE decode. The Refiner and backbone are dominated by kernel launch overhead rather than arithmetic, so further gains there want graph capture rather than more kernel fusion.

`VIDU_FAST_CUDNN` enables cuDNN benchmark mode and TF32 for cuDNN and cuBLAS. Benchmark mode selects convolution algorithms by timing them at run time, so the same seed stops producing the same video: three runs of one configuration spread 0.874 to 0.881 SSIM against the reference. That spread is wider than the difference between successive optimization steps, which makes it unusable for quality comparison. It is off by default and costs 3.7% throughput. TF32 on its own does not measurably affect output.

Set `project`, `build` and `models` as in [Linux setup](LINUX_NVIDIA.md), then reproduce the optimized row with:

```bash
"$build/bin/vidu_generate" \
  --model-root "$models" --avatar-size 384 640 \
  --image "$project/assets/demo/avatar_example_image.png" \
  --audio "$project/assets/demo/avatar_example_audio.wav" \
  --prompt-file "$project/assets/demo/avatar_example_prompt.json" \
  --duration 5 --exact-duration --seed 42 --cpu-threads 12 --benchmark \
  --cache-backbone-mxfp8 --cache-refiner-mxfp8 --cache-text-bf16 --sage-attention all \
  --nanovsr "$models/upscale_models/nanovsr_644k_x4.safetensors" --upscale 2 \
  --output "$run/384x640_2x.mp4"
```

For the baseline row, swap the two MXFP8 flags for `--cache-backbone-bf16`, keep `--cache-text-bf16`, and drop `--sage-attention`. Read `warm_generation_fps` from the emitted JSON, and compare frames with `ffmpeg -i candidate.mp4 -i reference.mp4 -lavfi ssim -f null -`.

### Throughput by avatar size

The same optimized configuration across base sizes on the 0.6 aspect the sample portrait uses. Both dimensions must be multiples of 32, so 512 and 640 take the nearest legal height rather than an exact 0.6. Real time is 24 fps.

| Base | Generation only | Real time | With NanoVSR 2× | Output | Real time |
| --- | ---: | ---: | ---: | --- | ---: |
| 384×640 | — | — | 40.66 fps | 768×1280 | 1.69× |
| 480×800 | 33.09 fps | 1.38× | 26.99 fps | 960×1600 | 1.12× |
| 512×864 | 27.47 fps | 1.14× | 22.90 fps | 1024×1728 | 0.95× |
| 640×1056 | 17.66 fps | 0.74× | 14.67 fps | 1280×2112 | 0.61× |
| 768×1280 | 11.45 fps | 0.48× | 9.68 fps | 1536×2560 | 0.40× |

Real time holds to a 512 short side without upscaling and to 480 with it. Cost grows slightly faster than pixel count because attention is quadratic in tokens: 768×1280 has 4.0× the pixels of 384×640 and takes 4.3× the warm time. NanoVSR itself scales with output pixels and stays a small share, from 0.82 s at a 480 base to 1.92 s at 768.

The backbone caps the latent grid at 4096 tokens. At 16× downsampling, 768×1280 occupies 3840 of them, which is why it is the largest size listed.

NanoVSR runs at 2× or 4× only. It is a ×4 network built from two pixel-shuffle stages, and 2× folds a halving resample into the final convolution's weights, which works because the factor is an integer. A fractional scale cannot fold that way and would need a separate resample pass over the ×4 output, costing more than 2× rather than less. A size between two of the rows above belongs to the base size, not the upscale factor.

## RTX 2080 Ti

### Single GPU (offline)

Single-GPU offline runs (`CUDA_VISIBLE_DEVICES=0`, `--duration 1 --exact-duration --fast-math`, 24 frames, `sm_75` Release build) fit the INT4 backbone directly in 11 GB VRAM and page the 16.7 GB INT8 Refiner via CUDA Unified Memory (`CudaWeightSet`).

| Base | NanoVSR | Output | Backbone | Refiner | LightVAE decode | NanoVSR | Status |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| 288×480 | none | 288×480 | 1.71 s | 181.41 s | 0.46 s | — | passed |
| 384×640 | 2× | 768×1280 | 2.73 s | 323.74 s | 0.54 s | 62.63 s (1st pass) | passed |
| 416×704 | 2× | 832×1408 | OOM | — | — | — | backbone OOM (`shape=[32,2641,128]`) |
| 480×800 | 2× | 960×1600 | OOM | — | — | — | backbone OOM (`shape=[1125,21760]`) |

**384×640** with **NanoVSR 2×** (`768×1280`) is the maximum 32-aligned portrait size verified on a single 11 GB RTX 2080 Ti without offloading the backbone.

### 4× RTX 2080 Ti (`--pipeline`)

With 4× RTX 2080 Ti (`288×480` base + NanoVSR `2×` → `576×960`, 5 s / 120 frames at 24 fps, `--fast-math --pipeline --benchmark`):

| Configuration | `pipeline_4gpu` warm | Total warm (incl. conditioning) | Throughput |
| --- | ---: | ---: | ---: |
| 4-GPU layer-sharded sequential baseline (`--no-pipeline`) | — | 25.56 s | 4.69 fps |
| 4-GPU concurrent pipeline baseline | 8.28 s | 9.18 s | 13.07 fps |
| + SM75 swizzled W8A8 GEMM, channels-last FP16 VAE, GPU NanoVSR handoff, overlapped `LatentUpscaler` | **6.52 s** | **7.42 s** | **16.17 fps** |

In the latest `16.17 fps` run (`pipeline_4gpu` first pass `7.91 s`, warm `6.52 s`), warm stage times split into `0.62 s` text conditioning, `0.24 s` audio conditioning, `0.04 s` initial pixel encode, `5.59 s` backbone (`11` calls on GPU 0+1), `4.52 s` Refiner (`10` calls on GPU 2+3), `0.72 s` LightVAE decode, `0.25 s` feedback encode, and `0.31 s` NanoVSR (`10` calls on GPU 3).

### Speech synthesis

MOSS-TTS-Nano-100M in ONNX, through onnxruntime's CUDA provider on the RTX 5090, synthesizes at about 4.5× real time: 2.24 s of audio in 0.50 s, 6.96 s in 1.58 s, 6.88 s in 1.50 s. The same graphs on the CPU provider run at 0.35–0.45×, so the avatar cannot be driven without the GPU provider — and the fallback is silent apart from one `libcufft.so.11` line, which is why `run-demo.sh` puts every `nvidia/*/lib` directory of the venv on `LD_LIBRARY_PATH`.

The model is autoregressive at 12.5 frames a second (3840 samples of 48 kHz stereo a frame), so cost tracks the length of the reply rather than the length of the text. Loading all four graphs takes about 7 s. The first CUDA call on a machine whose PTX cache is cold took 70 s; after that warmup is 1.0 s.

### Reading SSIM on an autoregressive pipeline

Whole-clip SSIM against a reference video measures trajectory divergence here, not image quality. The pipeline feeds each window's output back into the next window, so a last-bit arithmetic difference compounds across the ten steps. The optimized configuration scores 0.9895 on frame 1, decays to 0.965 by frame 8, and settles into a 0.83–0.93 band. Side-by-side frames show no blur, blocking or tiling seams, and sharpness matches the reference; what differs is head pose and hair position, which is a different sample rather than a worse one.

Use frame 1 SSIM as the correctness tripwire for kernel changes, where a real arithmetic error shows up before divergence can mask it. A faithful change holds above 0.98 there. Judge delivered quality by perceptual inspection and lip-sync against the driving audio instead, and do not trade throughput to push the whole-clip number back up.

Changing the backbone needs a run in the default math mode as well, not only the `--cache-backbone-mxfp8` path that throughput runs use. The two aligned-math modes take a separate branch through the attention fallback and have broken independently of the MXFP8 path.

## Repeat the comparison

Set `work`, `build`, and `models` as in [Linux setup](LINUX_NVIDIA.md). The optional Python reference uses the Vidu S3 checkout with the INT4 bundle additions. The mounted Git bundle preserves the exact commit used for the historical results. Its prerequisite is upstream revision `8bbc0e7fa769264212d85b4ab2eb1d3572b6bf85`. Install the Python reference dependencies following the reference checkout's setup instructions. Use a CUDA-enabled `torchrun` from that environment.

```bash
project="$PWD"
reference="$work/reference-vidu-s3"
run="$work/compare-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$run"
git clone https://github.com/shengshu-ai/Vidu-S3 "$reference"
git -C "$reference" fetch "$work/vidu-s3-reference-30c569b.bundle" refs/heads/main
git -C "$reference" checkout --detach FETCH_HEAD

for dimensions in 384x640 480x800 768x1280; do
  width=${dimensions%x*}
  height=${dimensions#*x}
  args=(--model-root "$models" --avatar-size "$width" "$height"
    --image "$project/assets/demo/avatar_example_image.png"
    --audio "$project/assets/demo/avatar_example_audio.wav"
    --prompt-file "$project/assets/demo/avatar_example_prompt.json"
    --duration 5 --exact-duration --seed 42 --cpu-threads 12
    --text-device cuda --dac-device cuda)
  "$build/bin/vidu_generate" "${args[@]}" --benchmark --output "$run/$dimensions-native.mp4"
  (cd "$reference" && PYTHONPATH="$reference" OMP_NUM_THREADS=12 \
    PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True \
    torchrun --standalone --nproc-per-node=1 scripts/benchmark_second_pass.py \
    --task avatar --variant mini "${args[@]}" --output "$run/$dimensions-reference.mp4")
  ffmpeg -hide_banner -i "$run/$dimensions-native.mp4" -i "$run/$dimensions-reference.mp4" \
    -lavfi ssim -an -f null - 2>"$run/$dimensions-ssim.log"
  ffmpeg -hide_banner -i "$run/$dimensions-native.mp4" -i "$run/$dimensions-reference.mp4" \
    -lavfi psnr -an -f null - 2>"$run/$dimensions-psnr.log"
done
```

The native report lists `warm_seconds`, `warm_model_timings`, `model_timings`, and `media.mux_probe_seconds`. Sum the reference report's `second_pass_benchmark.*.seconds` fields for its warm total. Keep the managed-memory live worker off during throughput runs. Use the Web demo timing panel when measuring live playout.


## NOTICE

LocAvatar

This product is based on Vidu S3.

Vidu S3 Avatar and the bundled Vidu S3 demo assets are based on work by
Beijing Shengshu Technology Co., Ltd. and the Shengshu Vidu S team.
Upstream project: https://github.com/shengshu-ai/Vidu-S3
The original upstream notice is reproduced in licenses/VIDU-S3-NOTICE.

LocAvatar adapts the Vidu S3 Avatar pipeline to a native C++/CUDA runtime,
including checkpoint loading, quantized inference, GPU kernels, streaming
video generation and optional NanoVSR upscaling. It adds a browser voice demo
with speech detection, recognition, dialogue and synthesis.

See LICENSE for the Vidu S3 Community Model License Agreement and
THIRD_PARTY_NOTICES.md for the terms and attributions of individual components.


## THIRD_PARTY_NOTICES.md

# Third-party notices

LocAvatar is based on Vidu S3. The [Vidu S3 Community Model License Agreement](LICENSE) includes the Acceptable Use Policy. Its attribution and a summary of LocAvatar's changes are in [NOTICE](NOTICE). The [original Vidu S3 notice](licenses/VIDU-S3-NOTICE) refers to paths in the upstream project.

## Model components

Model weights are downloaded as a separate [model bundle](https://huggingface.co/locraftapp/vidu-s3-avatar-mini-int4). See the bundle's license files and the upstream terms for each component.

| Component | Source and terms |
| --- | --- |
| Vidu S3 Avatar Mini backbone and Refiner | Shengshu Vidu S team. [Vidu S3 Community Model License Agreement](LICENSE). |
| Wan2.2 video VAE encoder | Copyright 2024–2025 The Alibaba Wan Team Authors. [Upstream weights](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B) · [Apache License 2.0](licenses/video-vae/LICENSE.Apache-2.0) · [Upstream notice](licenses/video-vae/NOTICE). |
| LightVAE decoder | Shengshu Vidu S team adapted the Wan VAE and trained the pruned decoder. The Wan-derived portions retain their Apache-2.0 terms. The decoder weights are covered by the [Vidu S3 agreement](LICENSE). [Upstream notice](licenses/video-vae/NOTICE). |
| Audio VAE | Based on [Descript Audio Codec](https://github.com/descriptinc/descript-audio-codec). DAC-derived code is copyright Descript. Vidu S team modifications and independently trained weights are copyright the Shengshu Vidu S team. [DAC MIT license](licenses/audio-vae/LICENSE.DAC-MIT) · [Vidu S3 Audio VAE MIT license](licenses/audio-vae/LICENSE) · [Upstream notice](licenses/audio-vae/NOTICE). |
| wav2vec2-base-960h | Meta. [Upstream model card](https://huggingface.co/facebook/wav2vec2-base-960h) · [Apache License 2.0](licenses/video-vae/LICENSE.Apache-2.0). |
| T5Gemma text encoder and tokenizer | Google. [Upstream model card](https://huggingface.co/google/t5gemma-9b-9b-prefixlm-it) · [Gemma Terms of Use](https://gemma.ai/resources/terms/) · [Gemma Prohibited Use Policy](https://gemma.ai/resources/prohibited_use_policy). |
| NanoVSR | See the NanoVSR MIT license included in the model bundle at `licenses/NanoVSR-MIT.txt`. |
| SenseVoice-Small-INT8 | [SenseVoice](https://github.com/FunAudioLLM/SenseVoice). See the license in the model bundle at `asr/sensevoice-small-int8/LICENSE`. |
| MOSS-TTS-Nano and MOSS Audio Tokenizer Nano | OpenMOSS. See the upstream model cards and license terms for [MOSS-TTS-Nano](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-Nano-100M) and [MOSS Audio Tokenizer Nano](https://huggingface.co/OpenMOSS-Team/MOSS-Audio-Tokenizer-Nano). |
| Silero VAD | [Silero VAD](https://github.com/snakers4/silero-vad), MIT. |

For redistribution of T5Gemma or a covered derivative, see the [Gemma distribution terms and required notice](https://gemma.ai/resources/terms/#31-distribution-and-redistribution), the [Gemma use restrictions](https://gemma.ai/resources/terms/#32-use-restrictions), and section V.4 of the [Vidu S3 agreement](LICENSE).

## Bundled libraries

| Component | License and attribution |
| --- | --- |
| NVIDIA CUTLASS and CuTe | [Bundled license](engines/nvidia/vidu-s3/third_party/cutlass/LICENSE.txt). |
| FlashAttention | [Upstream notice](engines/nvidia/vidu-s3/third_party/flash-attn/UPSTREAM-NOTICE.md) · [License files and attributions](engines/nvidia/vidu-s3/third_party/flash-attn). |
| SageAttention kernels from ComfyKitchen | [Bundled notice](engines/nvidia/vidu-s3/third_party/sage-attention/NOTICE) · [Apache License 2.0](licenses/video-vae/LICENSE.Apache-2.0). |
| nlohmann/json | [Bundled MIT license](engines/nvidia/vidu-s3/third_party/nlohmann/LICENSE.MIT). |

The native CLI invokes the system FFmpeg and FFprobe. The web bridge and frontend install their dependencies separately. See the [FFmpeg license information](https://ffmpeg.org/legal.html) and the license files shipped by each dependency.


## LICENSE

Vidu S3 Community Model License Agreement
Vidu S3 release date/License date: December 6, 2026

This Vidu S3 Community Model License Agreement (this “Agreement”) is entered into by and between Beijing Shengshu Technology Co., Ltd., a company duly incorporated and existing under the laws of the People's Republic of China (the “Licensor”), and the individual or entity exercising the rights granted under this Agreement (“Licensee”).

By clicking to accept, or by using, reproducing, modifying, distributing, running, or displaying any portion or element of the Vidu S3 Materials, Licensee agrees to be bound by this Agreement.

1. Definitions
For purposes of this Agreement:
1. “Vidu S3” means the artificial intelligence model developed by Licensor and designated as Vidu S3, including the model weights and other components expressly made available by Licensor under this Agreement.
2. “Vidu S3 Materials” means the model weights, source code, inference code, documentation, technical materials, and other materials relating to Vidu S3 that Licensor expressly releases or makes available under this Agreement. For clarity, any component not expressly released by Licensor is excluded from the Vidu S3 Materials.
3. “Derivative Models” means models created by modifying, fine-tuning, adapting, or otherwise developing from Vidu S3 or its model weights. For clarity, a model independently developed without using Vidu S3 Materials or Vidu S3 Outputs to train, distill, or otherwise develop such model shall not be deemed a Derivative Model.
4. “Outputs” means any content, information, or other results generated through the use of Vidu S3.
5. “Affiliate” means an entity that directly or indirectly controls, is controlled by, or is under common control with a party.
6. “Excluded Territories” means the European Union, the United Kingdom, the United States, and the Republic of Korea.
7. “Applicable Territory” means all countries and regions worldwide, excluding the Excluded Territories.
8. “Annual Revenue Threshold” means annual gross revenue exceeding USD 1,000,000 generated by Licensee and its Affiliates from products or services that incorporate, are powered by, or are materially derived from Vidu S3 or any Derivative Model, excluding applicable taxes, refunds, and rebates.

II. Grant of Rights
1. Subject to Licensee's compliance with this Agreement, Licensor grants Licensee a non-exclusive, non-transferable, royalty-free license, during the term of this Agreement, to:
  a. access, download, install, and use Vidu S3 Materials;
  b. reproduce and modify the Vidu S3 Materials;
  c. fine-tune, adapt, and create Derivative Models based on Vidu S3;
  d. use, reproduce, and distribute Outputs generated through the use of Vidu S3; and
  e. use the Vidu S3 Materials and Derivative Models for commercial and non-commercial purposes,
in each case solely within the Applicable Territory and subject to the restrictions set forth in this Agreement.
2. The rights granted under this Agreement include the right to use, reproduce, modify, distribute, sublicense, and commercially exploit the Vidu S3 Materials and Derivative Models within the Applicable Territory, subject to the terms of this Agreement.
3. Notwithstanding the territorial restrictions in this Agreement, including those in Sections V and VIII and Exhibit A, Licensee may exercise rights in an Excluded Territory solely to the extent expressly permitted under separate written authorization issued by Licensor or a party duly authorized by Licensor.
4. No rights are granted to any model components, datasets, source code, or other materials that Licensor has not expressly made available.
5. The accompanying Third-Party Notices (THIRD_PARTY_NOTICES.md) identify the third-party components provided with the Vidu S3 Materials and their applicable upstream license terms. Licensee’s rights and obligations with respect to each such component are governed by its applicable upstream terms.
6. If Licensee or its Affiliates exceed the Annual Revenue Threshold, Licensee must proactively notify Licensor that the threshold has been exceeded and obtain separate written authorization from Licensor before continuing to commercially exploit Vidu S3, any Derivative Model, or any product or service incorporating or powered by them.
7. The license granted under this Agreement does not include any right to use Licensor's trademarks, logos, or other brand assets, except for the attribution expressly permitted or required under this Agreement.

III. Distribution and Redistribution
1. Licensee may reproduce, distribute, publish, or otherwise make available the Vidu S3 Materials or any Derivative Model, in whole or in part, to third parties within the Applicable Territory, provided that Licensee:
  a. provides a copy of this Agreement to each recipient;
  b. ensures that each recipient's use of the Vidu S3 Materials and any Derivative Model is subject to terms no less protective of Licensor than this Agreement;
  c. clearly indicates any modifications made to the Vidu S3 Materials;
  d. retains all copyright, trademark, patent, and other proprietary notices included in the original Vidu S3 Materials; and
  e. includes the following notice in a reasonably accessible location in the distributed materials or accompanying documentation: “This product is based on Vidu S3.”
2. Licensee shall include a copy of this Agreement and any applicable NOTICE file provided by Licensor with each redistribution of the Vidu S3 Materials to Third Parties, other than through Hosted Services.
3. Licensee is encouraged to include the attribution “Powered by Vidu S3” in products or services incorporating Vidu S3, where reasonably practicable.
4. Licensee shall not remove, obscure, or alter any proprietary notices or attribution requirements contained in the Vidu S3 Materials.

IV. Additional Commercial Terms
1. Commercial Use. Licensee may use Vidu S3 and Derivative Models for commercial purposes within the Applicable Territory, subject to this Agreement.
2. Revenue Threshold. If Licensee or its Affiliates exceed the Annual Revenue Threshold, Licensee must proactively notify Licensor that the threshold has been exceeded and obtain separate written authorization from Licensor before continuing any commercial exploitation described in Section II. Licensor may determine the scope, conditions, and applicable fees of such authorization separately.
3. Agency and Resale. Licensee may provide agency, resale, distribution, or other commercialization services relating to Vidu S3 and Derivative Models within the Applicable Territory, provided that Licensee ensures that its customers, distributors, agents, and other downstream users comply with the applicable restrictions under this Agreement.
4. Flow-Down Obligations. The “Required Flow-Down Terms” are the applicable terms that Licensee must communicate to and make binding on its recipients, channel partners, or downstream users under this Agreement. A breach of the Required Flow-Down Terms by any such party constitutes a material breach of this Agreement by Licensee. Under Section VIII.2, Licensor may require Licensee to cause the relevant downstream party to cease the breach within thirty (30) days of receiving written notice. Licensor may terminate this Agreement immediately if the grounds in Section VIII.3 are met.
5. Attribution. Licensee shall prominently display “Vidu S3” on the user interface of any commercial product or service that uses Vidu S3 or any Derivative Model.

6. SaaS and API Services. Licensee may provide Vidu S3 and Derivative Models through SaaS, API, cloud-based, or other hosted services within the Applicable Territory, provided that Licensee:
  a. maintains reasonable technical and organizational security measures to protect the Vidu S3 Materials and related systems;
  b. does not disable, circumvent, or materially impair any safety mechanisms or guardrails provided with Vidu S3;
  c. establishes reasonable mechanisms for users to report abuse or potentially harmful use; and
  d. periodically reviews the safety and compliance of its services and takes appropriate remedial measures where necessary.
7. Output Restrictions. Licensee shall not use Outputs generated by Vidu S3 to train, fine-tune, distill, or otherwise improve any artificial intelligence model other than Vidu S3 and its Derivative Models.

V. Use Restrictions
1. Licensee shall not, and shall not permit any third party to:
  a. use Vidu S3, the Vidu S3 Materials, or any Derivative Model outside the Applicable Territory, except to the extent expressly permitted under the separate written authorization described in Section II;
  b. use Vidu S3 or any Derivative Model in violation of applicable laws or regulations;
  c. use Vidu S3 or any Derivative Model to develop, facilitate, or engage in military, warfare, weapons-related, or other prohibited activities;
  d. use Vidu S3 or any Derivative Model to generate, distribute, or facilitate illegal, harmful, discriminatory, or abusive content;
  e. use Vidu S3 or any Derivative Model for high-risk automated decision-making that may have significant effects on individuals, including decisions concerning employment, education, credit, insurance, healthcare, or access to essential services, without appropriate human oversight and safeguards;
  f. use Outputs to train, fine-tune, distill, or otherwise improve any artificial intelligence model other than Vidu S3 and its Derivative Models;
  g. remove, disable, bypass, or circumvent safety mechanisms, content filters, or other safeguards incorporated into Vidu S3;
  h. misrepresent Outputs as human-generated content where disclosure or labeling is required by applicable laws or regulations;
  i. use Vidu S3 or any Derivative Model to infringe, misappropriate, or otherwise violate any third party's intellectual property, privacy, publicity, or other legal rights; or
  j. Licensee shall not remove, obscure, alter, or otherwise tamper with any AI-generated content identifiers or watermarks embedded in or otherwise associated with the Outputs by Licensor, except as expressly permitted by Licensor or applicable laws and regulations, or
  k. engage in any activity prohibited under Exhibit A (Acceptable Use Policy).
2. Licensee shall comply with all applicable laws and regulations relating to artificial intelligence, data protection, privacy, intellectual property, cybersecurity, content moderation, and the labeling or disclosure of AI-generated content.
3. Licensee is responsible for its own use and deployment of Vidu S3 and any Derivative Model, including the use, publication, distribution, and commercialization of Outputs.
4. Third-Party Components. If Licensee uses or distributes T5Gemma provided with the Vidu S3 Materials, or any Model Derivative of that T5Gemma as defined in the Gemma Terms of Use, Licensee shall comply with the use restrictions in Section 3.2 of the Gemma Terms of Use, including the Gemma Prohibited Use Policy incorporated therein. If Licensee distributes any such component or model, including by making it or its functionality available through a Hosted Service as defined in the Gemma Terms of Use, Licensee shall incorporate those restrictions as enforceable terms in the applicable downstream agreement, notify downstream recipients of those restrictions, and comply with the other applicable requirements of Section 3.1 of the Gemma Terms of Use.

VI. Intellectual Property
1. Subject to Licensor’s rights in Vidu S3 and the Vidu S3 Materials (and the intellectual property therein), and to Licensee’s compliance with this Agreement, as between Licensor and Licensee, Licensee will own the modifications and derivative works of the Vidu S3 Materials created by or on behalf of Licensee, as well as any Derivative Models.
2. Except for the limited license expressly granted in this paragraph, no trademark license is granted under this Agreement. Licensee may not use any name or mark owned by or associated with Licensor or its Affiliates, except as reasonably and customarily necessary to describe and distribute the Vidu S3 Materials. Licensor grants Licensee a limited, non-exclusive, non-transferable license to use the “Vidu S3” mark within the Applicable Territory solely for the purpose of complying with Section III.3, subject to applicable trademark laws. All goodwill arising from such use shall inure to the benefit of Licensor.
3. If Licensee brings or asserts any suit or other legal proceeding (including any cross-claim or counterclaim) against Licensor or any other person alleging that the Vidu S3 Materials, any Output, or any portion thereof infringes any intellectual property or other right owned by or licensable by Licensee, all licenses granted under this Agreement shall terminate upon the filing of such suit or proceeding. Licensee shall defend, indemnify, and hold harmless Licensor and its Affiliates against any Third-Party claim arising out of or relating to the use or distribution of the Vidu S3 Materials by Licensee or any Third Party.
4. Licensor claims no ownership rights in the Outputs generated by Licensee or its users. Licensee and its users are solely responsible for the Outputs and any subsequent use thereof.

VII. Disclaimers and Limitation of Liability
1. THE VIDU S3 MATERIALS AND ANY OUTPUTS ARE PROVIDED “AS IS” AND “AS AVAILABLE”, WITHOUT WARRANTIES, REPRESENTATIONS OR CONDITIONS OF ANY KIND, WHETHER EXPRESS, IMPLIED, STATUTORY OR OTHERWISE, INCLUDING ANY WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, NON-INFRINGEMENT, ACCURACY, COMPLETENESS, RELIABILITY, AVAILABILITY OR UNINTERRUPTED OPERATION.
2. TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, LICENSOR SHALL NOT BE LIABLE FOR ANY CLAIMS, LOSSES, DAMAGES, LIABILITIES, COSTS OR EXPENSES ARISING OUT OF OR IN CONNECTION WITH THIS AGREEMENT, THE VIDU S3 MATERIALS OR ANY OUTPUTS, WHETHER IN CONTRACT, TORT (INCLUDING NEGLIGENCE), STRICT LIABILITY OR OTHERWISE, INCLUDING ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, EXEMPLARY OR PUNITIVE DAMAGES, OR ANY LOSS OF PROFITS, REVENUE, DATA, GOODWILL, BUSINESS OPPORTUNITIES OR BUSINESS INTERRUPTION, REGARDLESS OF WHETHER LICENSOR HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.
3. Nothing in this Agreement excludes or limits any liability that cannot be excluded or limited under applicable law.

VIII. Term and Termination
1. This Agreement takes effect when Licensee first accesses, downloads, installs, uses, modifies, or distributes any portion of the Vidu S3 Materials, and shall remain effective until terminated in accordance with this Section.
2. Licensor may terminate this Agreement if Licensee materially breaches any provision of this Agreement and fails to remedy such breach within thirty (30) days after receiving written notice from Licensor, where such breach is capable of remedy.
3. Licensor may immediately suspend or terminate the rights granted under this Agreement if Licensee:
  a. uses Vidu S3 or any Derivative Model outside the Applicable Territory, except to the extent expressly permitted under the separate written authorization described in Section II;
  b. engages in any activity prohibited under Section V or Exhibit A;
  c. after the Annual Revenue Threshold is exceeded, continues any commercial exploitation described in Section II without obtaining the written authorization required under that Section; or
  d. commits a breach that cannot reasonably be remedied.
4. Upon termination of this Agreement, Licensee shall immediately cease accessing, using, reproducing, distributing, and commercializing the Vidu S3 Materials and any Derivative Models, cease using and delete or destroy all copies of the Vidu S3 Materials in its possession or control, and notify all downstream recipients that its authorization under this Agreement has terminated.
5. Sections that by their nature should survive termination, including provisions relating to intellectual property, use restrictions, disclaimers, limitation of liability, and dispute resolution, shall survive termination.

IX. Governing Law and Dispute Resolution
1. This Agreement shall be governed by and construed in accordance with the laws of the People's Republic of China.
2. Any dispute, controversy, or claim arising out of or in connection with this Agreement, including any question regarding its existence, validity, interpretation, performance, breach, or termination, shall be submitted to the Beijing International Arbitration Court for arbitration in Beijing in accordance with its arbitration rules in effect at the time of applying for arbitration.
3. The arbitral award shall be final and binding upon both parties.

X. Contact Us
For technical inquiries, please contact us at openvidus@shengshu.ai. For business inquiries or licensing matters, please contact us at vidu-s.maas@shengshu.ai or website contact form (https://platform.vidu.com/vidu-stream/s3-license-request).

Exhibit A – Acceptable Use Policy
This Acceptable Use Policy (“AUP”) forms an integral part of the Vidu S3 License Agreement. Licensee shall ensure that its use of Vidu S3, the Vidu S3 Materials, Derivative Models, and Outputs complies with this AUP.
Licensee shall not use, or permit any third party to use, Vidu S3 or any Derivative Model to:
1. Generate, distribute, or facilitate content involving child sexual abuse or exploitation, sexual exploitation, or any other form of abuse or exploitation of minors.
2. Create or distribute content that threatens, harasses, intimidates, defames, or incites violence against any individual or group.
3. Generate or facilitate discriminatory content or conduct based on protected characteristics, including race, ethnicity, nationality, gender, religion, disability, or other legally protected status.
4. Promote, facilitate, or provide instructions for acts of violence, terrorism, extremism, or other serious physical harm.
5. Develop, manufacture, acquire, or facilitate weapons, explosives, chemical or biological agents, or other dangerous materials for unlawful or harmful purposes.
6. Develop, distribute, or deploy malware, ransomware, viruses, or other malicious software, or facilitate unauthorized access to systems, networks, or data.
7. Conduct phishing, fraud, scams, identity theft, impersonation, or other deceptive or fraudulent activities.
8. Generate content that impersonates a real person or misleads others about the identity, endorsement, or participation of a real person without appropriate authorization.
9. Infringe, misappropriate, or otherwise violate any third party's intellectual property, privacy, publicity, or other legal rights.
10. Circumvent, disable, or interfere with safety mechanisms, content moderation systems, access controls, or other technical safeguards incorporated into Vidu S3.
11. Use Outputs generated by Vidu S3 to train, fine-tune, distill, or otherwise improve any artificial intelligence model other than Vidu S3 and its Derivative Models.
12. Use Vidu S3 or any Derivative Model for military, warfare, weapons-related, or other prohibited purposes.
13. Use Vidu S3 or any Derivative Model in the Excluded Territories, except to the extent expressly permitted under the separate written authorization described in Section II.
14. Engage in any other activity that violates applicable laws or regulations or that may reasonably result in material harm to individuals, society, or public interests.
15. Use Vidu S3 or any Derivative Model to generate or facilitate fake online engagement, including fake reviews, fabricated interactions, or other deceptive activities intended to manipulate public opinion or mislead the public.
16. Engage in any unauthorized or unlicensed professional activity, including financial, legal, medical, healthcare, or other regulated professional services.
Licensee shall take reasonable measures to prevent violations of this AUP by its employees, contractors, customers, distributors, and other downstream users. Licensor reserves the right to suspend or terminate the license in accordance with this Agreement in the event of a violation of this AUP.
