# PhotocullGeRE for Windows (`Photo-cull-GeRE-for-win-release`)

**`PhotocullGeRE for Windows`** is the Windows 11 (`x86_64`) + **NVIDIA CUDA (RTX)** + **Edge WebView2** native port of **[`PhotocullGeRE`](https://github.com/Hastin-moe/Photo-cull-GeRE)** — a photography culling, DIT ingest, real-time `RGBA16F` color grading, and spectral film darkroom studio.

Built in parallel with the Apple Silicon (`macOS arm64`) flagship edition, the Windows edition preserves the unified single-port local gateway, zero-chroma CIE $L^*$ darkroom UI, 5-language localization (`en`, `zh-CN`, `zh-TW`, `ja`, `ko`), `DCIM` 100% zero-write memory-card protection, and strict **Protocol v1.1** process isolation for the companion GPLv3 Spectral Film Lab — while replacing every Apple-only hardware layer with native **Win32 hybrid P/E-core scheduling**, **CuPy NVRTC CUDA kernels**, **ONNX Runtime CUDA**, and **Microsoft Edge WebView2**.

- **Architecture Whitepaper**: [ARCHITECTURE.md](ARCHITECTURE.md)
- **Windows Multi-Camera Benchmarks**: [docs/BENCHMARK_WIN.md](docs/BENCHMARK_WIN.md)
- **Companion Film Lab CUDA Port (GPLv3)**: [docs/FILM_LAB_CUDA.md](docs/FILM_LAB_CUDA.md) · [`Photo-cull-GeRE-film` (`win-cuda-port`)](https://github.com/Hastin-moe/Photo-cull-GeRE-film/tree/win-cuda-port)
- **macOS → Windows Porting Guide**: [docs/PORTING_GUIDE.md](docs/PORTING_GUIDE.md)
- **Engineering Worklog**: [docs/WORKLOG.md](docs/WORKLOG.md)
- **Changelog**: [CHANGELOG.md](CHANGELOG.md)
- **Repository Guide**: [REPO_GUIDE.md](REPO_GUIDE.md)

---

## Ecosystem & Related Repositories

| Repository | Platform / Role | Visibility | License |
| --- | --- | :-: | :-: |
| **[`Hastin-moe/Photo-cull-GeRE-for-win-release`](https://github.com/Hastin-moe/Photo-cull-GeRE-for-win-release)** *(this repo)* | Windows 11 + CUDA docs, benchmarks & release archives | Public | Proprietary |
| **[`Hastin-moe/Photo-cull-GeRE-for-win-srs`](https://github.com/Hastin-moe/Photo-cull-GeRE-for-win-srs)** | Windows host compatibility layer (`win_host_compat`), CUDA darkroom & test/benchmark source | Private | Proprietary |
| **[`Hastin-moe/Photo-cull-GeRE-film`](https://github.com/Hastin-moe/Photo-cull-GeRE-film/tree/win-cuda-port)** (`win-cuda-port`) | Independent Spectral Film Lab plugin (Apple Metal + **NVIDIA CUDA**) | Public | **GPLv3** |
| **[`Hastin-moe/Photo-cull-GeRE`](https://github.com/Hastin-moe/Photo-cull-GeRE)** | Flagship macOS Apple Silicon docs & Pre-A releases | Public | Proprietary |
| `Hastin-moe/Photo-cull-GeRE-src` | Flagship macOS Apple Silicon main-app source | Private | Proprietary |

---

## Lineage & Tribute

`PhotocullGeRE for Windows` carries forward the product design, photography domain craft, and open plugin ecosystem established by:
- **[`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)** & **[`Photo-cull-GeRE`](https://github.com/Hastin-moe/Photo-cull-GeRE)** (Apple Silicon flagship architecture);
- **[`spektrafilm`](https://github.com/andreavolpato/spektrafilm)** by **Andrea Volpato** (KTH Royal Institute of Technology; `GPL-3.0-or-later`, spectral datasets `CC BY-SA 4.0`, pinned commit `3bb2c2d`) powering the independent GPLv3 Film Lab plugin.

---

## Architecture Mapping: Apple Silicon (`GeRE`) vs. Windows (`GeRE-Win`)

| Subsystem | macOS Apple Silicon (`Photo-cull-GeRE`) | Windows 11 x86_64 (`Photo-cull-GeRE-for-win`) | Verified Real-Hardware Impact (i9-13900KF + RTX 4090) |
| --- | --- | --- | --- |
| **Hardware Profiling & Scheduling** | `sysctl` / `ioreg` (`S0–S3`), `pthread` P/E QoS, `vm_pressure` | Win32 `GetLogicalProcessorInformationEx` (`EfficiencyClass` exact P/E masks, **`W0–W3`**), `SetThreadPriority` + `SetThreadAffinityMask`, `GlobalMemoryStatusEx` (`NORMAL`/`WARN`/`CRITICAL`) + `gere-busy.json` | Exact 8P/16T + 16E/16T detection on hybrid Intel CPUs; 913 multi-camera RAW/JPG originals (23.49 GB) culled in **`31.46 s`** (`29.02 photos/s`) |
| **Desktop Host & WebGL2 Darkroom** | `PyObjC` + Apple `WKWebView` | **`pywebview` (`edgechromium` / Edge WebView2)** with ANGLE D3D11/Vulkan WebGL2 `RGBA16F`, native STA folder picker, and close-guard hook | Full `6/6` desktop selftest pass; preserves zero-build frontend & `/api/view/sync` |
| **Darkroom Full-Res Color & 3D LUT Export** | MLX Metal (`accel_metal.py`, 60.1 MP `.DNG`: `718.5 ms`) | **CuPy NVRTC Fused CUDA Kernel** (`win_accel_cuda.py`): direct `uint16` upload, VRAM-cached Bradford matrix + 1D tone LUT + 33³ `.cube` 3D LUT, GPU-side `uint8`/`uint16` quantization | Leica 60.4 MP `.DNG`: **`102.41 ms`** (`uint8`, `590.0 MP/s`, **`7.0×` faster than Mac**) / **`151.28 ms`** (`uint16`, `max Δ = 0.000008`, **`PSNR 107.12 dB`**) |
| **Spectral Film Lab (GPLv3 Plugin)** | MLX Metal (`Photo-cull-GeRE-film` `1.0-beta-GeRE`, 60 MP: `~15.4 s`) | Unified `accel/xp.py` (Metal + **CuPy CUDA**) + 3 custom CUDA `RawKernel`s (modal IIR Gaussian, counter-based Poisson/emulsion grain, 2-scale à-trous RAW chroma NR) + `cuFFT` diffusion + selectable **`4:4:4 / 4:2:2 / 4:2:0`** chroma subsampling | **`53/53` `--real` parity tests passed** (0 failures, 0 skips); 60.4 MP `.DNG` full spectral export **`4.22 s`** (`14.30 MP/s`, **`3.65×` faster than M4 Pro**); 50 MP `.JPG` inspect **`0.32 ms`** |
| **Card Safety & Plugin Isolation** | APFS `clonefile` + `/Applications/*.app` Protocol v1.1 discovery | Win32 `GetVolumeInformationW` volume-label `DCIM` zero-write protection, NTFS same-volume hardlink / forced `DCIM` safe `copy2` `VIDEO/` archiver, `CREATE_NO_WINDOW` Protocol v1.1 bundle discovery | Verified E2E dual-process `/ping` + `/api/perf` CUDA handoff & 100% zero-write `DCIM` enforcement |

---

## Current Milestone Status (`Win-Pre-A · Foundation & CUDA Parity`)

| Track | Status | Verification Evidence |
| --- | --- | --- |
| **Windows Python 3.13 + Self-Contained CUDA 12.9 Runtime** | Verified | `CPython 3.13.18` (`uv`), 54 native `win_amd64` binary wheels + `spektrafilm 0.3.4`, zero standalone CUDA Toolkit required (`8/8` env selftest) |
| **Windows Host Compatibility Layer (`win_host_compat`)** | Verified | `14/14` unit & RTX 4090 accuracy tests passed; `6/6` Edge WebView2 desktop selftest passed |
| **Film Lab Windows + CUDA Port (`Photo-cull-GeRE-film`)** | Verified | `--selftest 8/8`, stub suite `30/30`, full `--real` RTX 4090 parity suite `53/53`, E2E Protocol v1.1 handoff passed |
| **Multi-Camera Real-Media Non-AI Benchmark** | Verified | 913 real originals (`23.49 GB`: Leica M11 `.DNG`, Sony α1 II `.ARW`, Panasonic `.RW2+.JPG` + 20 videos, 50 MP `.JPG`) — [docs/BENCHMARK_WIN.md](docs/BENCHMARK_WIN.md) |
| **Full Main App Binary Release (`.exe` Installer)** | Planned (Next Stage) | Pending integration of `win_host_compat` into main app source repository |

---

## System Requirements (Windows Target)

- **OS**: Windows 11 (`64-bit x86_64`, Build 22000+ recommended; Microsoft Edge WebView2 Runtime pre-installed)
- **GPU (Recommended)**: NVIDIA GeForce RTX 20/30/40/50 series (CUDA Driver ≥ 560; self-contained CUDA 12.9 runtime DLLs bundled inside `.venv` — no separate CUDA Toolkit installation required). Non-NVIDIA systems automatically fall back to multi-core CPU (`numba` / `spektrafilm` reference).
- **Memory**: 16 GB RAM minimum (`W1`); 32–64 GB RAM + ≥ 12 GB VRAM recommended (`W2–W3`) for 50–60 MP RAW workflows.

---

## License

`PhotocullGeRE for Windows` is proprietary software (`Copyright (c) 2026 Hastin-moe. All rights reserved.`). See [LICENSE](LICENSE).

The companion Spectral Film Lab (`Photo-cull-GeRE-film`, powered by [`spektrafilm`](https://github.com/andreavolpato/spektrafilm) by Andrea Volpato) is an independent program licensed under **GNU GPL v3.0 or later** and is kept strictly process-isolated over **Protocol v1.1** (`Mere Aggregation` when distributed side-by-side). Its complete GPLv3 source code is published independently at [`https://github.com/Hastin-moe/Photo-cull-GeRE-film`](https://github.com/Hastin-moe/Photo-cull-GeRE-film).
