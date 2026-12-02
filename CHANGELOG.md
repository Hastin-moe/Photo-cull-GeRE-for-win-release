# Changelog (`PhotocullGeRE for Windows`)

Dates are in Asia/Shanghai (`UTC+8`).

---

## 2026-12-02 · Windows Milestone W1: Full RTX CUDA Film Lab Port, Host Compatibility Layer, Multi-Camera Benchmarks & Audited Color-Science Preview Pipeline

### 1. Windows Host Compatibility Layer (`win_host_compat`, 14/14 Tests Passed)
- **`win_hw.py`**: Added Win32 `GetLogicalProcessorInformationEx` (`EfficiencyClass`) P-core / E-core topology probing (`8P/16T` + `16E/16T` verified on Intel i9-13900KF), `W0–W3` adaptive hardware tier derivation, `SetThreadPriority` + `SetThreadAffinityMask` QoS helpers, and `MemoryBroker` (`GlobalMemoryStatusEx` `NORMAL/WARN/CRITICAL` + atomic `~/.photo-cull-gere/apps/gere-busy.json` leases).
- **`win_accel_cuda.py`**: Implemented fused NVRTC CuPy CUDA darkroom color & 3D LUT pipeline (direct `uint16` upload, VRAM-cached Bradford ProPhoto→sRGB matrix, 1D tone LUT, 33³ `.cube` 3D LUT trilinear interpolation, GPU-side `uint8`/`uint16` quantization). Verified on real 50–60 MP RAWs: **`102.41 ms`** (`590.0 MP/s`) on 60.4 MP Leica `.DNG` (`uint8`) and **`151.28 ms`** (`uint16`, `max Δ = 0.000008`, **`PSNR 107.12 dB`** vs CPU `float64` reference).
- **`win_plugins.py`**: Implemented Windows Protocol v1.1 plugin discovery (`~/.photo-cull/plugins/*.json` + sibling/`%LOCALAPPDATA%\Programs`/`%ProgramFiles%` `plugin-manifest.json`) with silent `CREATE_NO_WINDOW` process launching and verified E2E live `/ping` + `/api/perf` CUDA handoff with `Photo-cull-GeRE-film`.
- **`win_archive.py`**: Implemented Win32 `GetVolumeInformationW` volume-label resolution (fixing Windows `Path("E:\\").name == ""` collisions), 100% `DCIM` zero-write enforcement, and companion `VIDEO/` archiving (same-volume NTFS hardlink for non-DCIM, forced safe `shutil.copy2` for DCIM).
- **`win_desktop.py`**: Implemented `pywebview` (`edgechromium` / Edge WebView2) desktop host wrapper with STA native folder picker, close-guard hook, and headless `--selftest` (**`6/6` passed**).

### 2. Companion Film Lab Windows + CUDA Port (`Photo-cull-GeRE-film`, Branch `win-cuda-port`)
- **Unified Metal / CUDA GPU Backend (`accel/xp.py`)**: Abstracted GPU array operations to support both Apple Silicon `MLX Metal` (unchanged) and Windows/Linux `CuPy CUDA` with explicit `to_numpy()` handling.
- **1:1 CUDA `RawKernel` Ports**: Ported all 3 custom Metal kernels to NVRTC CUDA (`pcf_iir_cols` 3-pole modal Young–van Vliet IIR Gaussian, `pcf_poisson` & `pcf_emulsion` counter-based `lowbias32` grain samplers, and `pcf_chroma_bilateral_1d` 2-scale à-trous joint bilateral RAW chroma NR) plus `cuFFT` optical diffusion filters and GPU `lensfun` resampling.
- **Full Numerical Parity Verified**: Passed `--selftest` (**`8/8`**), stub regression (**`30/30`**), and full `--real` RTX 4090 vs `spektrafilm` `float64` CPU parity suite (**`53/53` passed, 0 failures, 0 skips**).
- **Windows Platform Fixes**: Fixed `accel/hw.py` 64 GB RAM misdetection (previously defaulted to 8 GB clamp), fixed `E:\DCIM` drive-root labeling in `paths.py`, replaced HTTP-thread `tkinter` dialog in `server.py` with non-blocking STA PowerShell `FolderBrowserDialog`, and added `Launch-Film-Lab.bat`, `Run-Selftest-Win.bat`, and `tools/build_win_app.py`.

### 3. Color-Science Audited Preview Pipeline & Selectable `4:4:4 / 4:2:2 / 4:2:0` Chroma Subsampling
- **Zero-Decode Header Inspect**: Replaced `ImageOps.exif_transpose(Image.open(p))` in `session.py:inspect_photo()` with header-only `im.size` + EXIF Tag `274`, accelerating 50 MP `.JPG` inspection **`324×`** (`103.89 ms → 0.32 ms` median).
- **Audited Curve-Aware `float32` Linear-Light Preview Scaling**:
  - Removed lossy `im.draft()` DCT truncation; uses `PIL.ImageCms.getProfileDescription()` (preventing false positives from Adobe copyright strings in sRGB/P3 ICC profiles) and EXIF SubIFD `ColorSpace=2` to distinguish `sRGB / Display P3`, `Adobe RGB (γ=563/256)`, `ProPhoto / ROMM (γ=1.8)`, and `linear ProPhoto` (applying Bradford ProPhoto→sRGB matrix on linear 16/32-bit TIFF & OpenImageIO `.exr`, while keeping 8-bit sRGB TIFFs free of double-gamma washout).
  - Replaced uniform 16-bit linear OETF LUT (which caused `code 1 → 0` shadow collapse in Adobe RGB) with direct analytical `float32` OETF (`0..255` exact lossless round-trip on sRGB, Adobe RGB, and ProPhoto).
  - Fixed `mode="P"` (palette PNG) and `mode="CMYK"` JPEG/TIFF handling, prevented double-rotation via `cv2.IMREAD_IGNORE_ORIENTATION` (bit-exact across EXIF Orientations `1..8`), and added ratio-adaptive linear filtering (`INTER_AREA` / `BOX` for `ratio ≥ 2.0`, `INTER_CUBIC` / `BICUBIC` for `1.0 < ratio < 2.0`).
- **Selectable `4:4:4 / 4:2:2 / 4:2:0` Chroma Subsampling**: Exposed across `export.py` (JPEG `subsampling=0/1/2` & 10-bit HEIF `chroma=444/422/420`), `session.py` (`thumbnail` with isolated cache keys), `server.py`, and the 5-language Darkroom Export UI (`zh-CN`, `zh-TW`, `en`, `ja`, `ko`).

### 4. Real-Hardware Multi-Camera Non-AI Benchmark (913 Originals · 23.49 GB)
- **Local Culling (8 P-Core)**: 913 clean originals across Leica M11 `.DNG`, Sony α1 II `.ARW`, Panasonic `.RW2+.JPG` (+ 20 videos), and 50 MP `.JPG` completed in **`31.46 s`** (`29.02 photos/s`; Panasonic hybrid card `37.93 photos/s`; Sony `.ARW` `21.96 photos/s`).
- **Darkroom CUDA Export**: Leica 60.4 MP `.DNG` **`102.41 ms`** (`590.0 MP/s`), Sony 53.5 MP `.ARW` **`88.62 ms`** (`603.5 MP/s`), Panasonic 20.4 MP `.RW2` **`37.51 ms`** (`543.2 MP/s`).
- **Spectral Film Lab CUDA**: Leica 60.4 MP `.DNG` full export **`4.22 s`** (`14.30 MP/s`), Sony 53.5 MP `.ARW` **`3.84 s`** (`13.93 MP/s`), Panasonic 20.4 MP `.RW2` **`1.30 s`** (`15.68 MP/s`; Stage 1 chroma noise `-70.1%`, luma `100.26%`).
