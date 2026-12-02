# PhotocullGeRE for Windows — Non-AI Multi-Camera Benchmark Report

> **Date**: 2026-12-02 (`UTC+8`)  
> **Scope**: Non-AI end-to-end local culling, darkroom CUDA 3D LUT export, and spectral Film Lab CUDA benchmarks (100% read-only on source media; Vision LLM evaluation excluded).  
> **Test Hardware**: Windows 11 Pro (`10.0.26200`) · Intel Core i9-13900KF (`8P + 16E`, 32 threads) · 63.8 GB RAM · NVIDIA GeForce RTX 4090 (`24.0 GB VRAM`, Driver `616.92`, CUDA UMD `13.4`) · Tier **`W3`**.  
> **Corpus**: 913 clean camera originals (`23.49 GB`) spanning Leica M11 (60.4 MP `.DNG`), Sony α1 II (53.5 MP `.ARW`), Panasonic hybrid card (20.4 MP `.RW2 + .JPG` + 20 companion videos), and 50 MP `.JPG`.

---

## 1. Suite 1 · Local Culling & Decoding Throughput (8 P-Core Workers, Non-AI)

Aggregate throughput across **913 originals (`23.49 GB`)**: **`31.46 s`** (**`29.02 photos/s`**).

| Camera Folder / Card | Photos (Size) | Formats | Total Time | Throughput (`photos/s`) | 2400px Decode (Median) | Vectorized Laplacian (Median) | E-Core XMP (4 Workers) | Peak RSS | `DCIM` / Videos |
| --- | :-: | --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| Leica M11 (`100LEICA`) | 77 (`5.76 GB`) | `.dng` | **`4.22 s`** | **`18.26`** | `366.4 ms` | `26.4 ms` | `22.1 ms` | `1,937 MB` | `False / 0` |
| Sony Card A (`DCIM\10061117`) | 31 (`1.79 GB`) | `.arw` | **`1.41 s`** | **`22.02`** | `292.3 ms` | `35.2 ms` | `9.1 ms` | `1,904 MB` | **`True`** `/ 0` |
| Sony Card B (`DCIM\10161127`) | 37 (`2.04 GB`) | `.arw` | **`1.69 s`** | **`21.96`** | `290.1 ms` | `29.4 ms` | `9.5 ms` | `2,010 MB` | **`True`** `/ 0` |
| Panasonic Hybrid (`DCIM\103_PANA`) | 565 (`10.17 GB`) | `.rw2` + `.jpg` | **`14.89 s`** | **`37.93`** | `253.5 ms` | `20.5 ms` | `135.5 ms` | `1,240 MB` | **`True`** `/ 20 vid` |
| 50 MP JPEG Set A | 161 (`2.89 GB`) | `.jpg` | **`7.26 s`** | **`22.17`** | `327.3 ms` | `20.2 ms` | `33.7 ms` | `805 MB` | `False / 0` |
| 50 MP JPEG Set B | 42 (`0.84 GB`) | `.jpg` | **`1.99 s`** | **`21.15`** | `322.5 ms` | `18.8 ms` | `9.3 ms` | `895 MB` | `False / 0` |
| **Aggregate Total** | **913 (`23.49 GB`)** | Multi-Camera | **`31.46 s`** | **`29.02`** | — | — | — | — | — |

---

## 2. Suite 2 · Darkroom Fused CUDA Color & 33³ 3D LUT Export (`win_accel_cuda`)

Includes host `uint16` upload → linear ProPhoto EV/WB/highlight roll-off/vignette → Bradford ProPhoto→sRGB → sRGB OETF → 1D tone LUT → VRAM-cached 33³ `.cube` 3D LUT → GPU-side quantization → host readback (3-run median after warmup), validated against CPU `float64` reference on central `1024×1024` crops:

| Camera Sample | Resolution (MP) | Full RAW/IMG Decode | CUDA `uint8` (Time / Throughput) | CUDA `uint16` (Time / Throughput) | `uint16` `max Δ` / `PSNR` vs CPU `float64` | LRU Round-Trip Switch |
| --- | :-: | :-: | :-: | :-: | :-: | :-: |
| Leica M11 `.DNG` (`76.5 MB`) | `9536×6336` (**60.42 MP**) | `3,508.5 ms` | **`102.41 ms`** (`590.0 MP/s`) | **`151.28 ms`** (`399.4 MP/s`) | **`0.000008`** / **`107.12 dB`** | `0.0001 ms` |
| Sony α1 II `.ARW` (`58.3 MB`) | `8704×6144` (**53.48 MP**) | `1,987.2 ms` | **`88.62 ms`** (`603.5 MP/s`) | **`134.76 ms`** (`396.8 MP/s`) | **`0.000008`** / **`107.18 dB`** | `0.0001 ms` |
| Panasonic `.RW2` (`34.1 MB`) | `5208×3912` (**20.37 MP**) | `704.6 ms` | **`37.51 ms`** (`543.2 MP/s`) | **`51.21 ms`** (`397.8 MP/s`) | **`0.000008`** / **`107.12 dB`** | `0.0001 ms` |
| Sony 50 MP `.JPG` (`20.4 MB`) | `5760×8640` (**49.77 MP**) | `2,708.6 ms` | **`83.78 ms`** (`594.0 MP/s`) | **`126.65 ms`** (`392.9 MP/s`) | **`0.000008`** / **`107.27 dB`** | `0.0001 ms` |

---

## 3. Suite 3 · Spectral Film Lab (`Photo-cull-GeRE-film` on RTX 4090 CUDA)

### 3.1 Click Header Inspection (`inspect_photo`, 10-file median per format)
| Format | Resolution | Pre-Optimization | Post-Optimization (Header-Only) |
| :-: | :-: | :-: | :-: |
| `.DNG` (Leica 60.4 MP) | `9536×6336` | `0.78 ms` | **`0.77 ms`** |
| `.ARW` (Sony 53.5 MP) | `8704×6144` | `1.03 ms` | **`1.06 ms`** |
| `.RW2` (Panasonic 20.4 MP) | `5208×3912` | `1.04 ms` | **`1.04 ms`** (Mac `GeRE`: `4.23 ms`, **`4.1×` faster**) |
| `.JPG` (Sony 50 MP) | `5760×8640` | `103.89 ms` | **`0.32 ms`** (warm median, **`324×` faster**) |

### 3.2 Full-Resolution Spectral Film Development (`Portra 400 + Endura + grain_chroma=0% + Luma Sharpen`)
| Sample RAW | Resolution (MP) | 1440P `4:4:4` Linear Preview | Stage 1 RAW Chroma NR (Drop / Luma Keep) | `lensfun` 1440P GPU (Cold → Warm) | 1440P Develop | Full-Res Standard | Full-Res `fast_lut` |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| Leica M11 `.DNG` | **60.42 MP** | `359.0 ms` | **`366.3 ms`** (`-25.9%` / `100.05%`) | `1,592 → 31 ms` (**`51×`**) | **`581 ms`** | **`4.22 s`** (`14.30 MP/s`) | **`4.09 s`** (`14.77 MP/s`) |
| Sony α1 II `.ARW` | **53.48 MP** | `199.4 ms` | **`309.9 ms`** (`-49.1%` / **`100.00%`**) | `1,272 → 84 ms` (**`15×`**) | **`288 ms`** | **`3.84 s`** (`13.93 MP/s`) | **`3.65 s`** (`14.65 MP/s`) |
| Panasonic `.RW2` | **20.37 MP** | `52.3 ms` | **`124.8 ms`** (**`-70.1%`** / `100.26%`) | `407 → 87 ms` (`4.7×`) | **`310 ms`** | **`1.30 s`** (`15.68 MP/s`) | **`1.23 s`** (`16.63 MP/s`) |

- **8-Stock Classic Contact Sheet (`640px`)**: **`884.3 ms`**.

---

## 4. Side-by-Side Comparison: Apple Silicon `GeRE` vs. Windows RTX 4090 `GeRE`

| Benchmark Metric | Apple Silicon (`Photo-cull-GeRE`) | Windows (`i9-13900KF + RTX 4090`) | Relative Speedup |
| --- | :-: | :-: | :-: |
| Sony `.ARW` Culling Throughput (Non-AI) | `21.61 photos/s` | **`21.96 – 22.02 photos/s`** | `1.02×` (parity) |
| Panasonic Hybrid Card Culling (`.RW2+.JPG`) | `24.79 photos/s` | **`37.93 photos/s`** | **`1.53×`** |
| 60 MP `.DNG` Darkroom + 3D LUT Export | `718.5 ms` (`max Δ = 0.00027`, `PSNR 54–57 dB`) | **`102.41 ms`** (`uint8`) / **`151.28 ms`** (`uint16`, `max Δ = 8e-6`, `PSNR 107.1 dB`) | **`4.7× – 7.0×`** |
| `.RW2` Click Inspection (`inspect_photo`) | `4.23 ms` | **`1.04 ms`** | **`4.1×`** |
| 60 MP Full Spectral Film Export (`spektrafilm`) | `~15.4 s` (M4 Pro MLX Metal) | **`4.22 s`** (RTX 4090 CuPy CUDA) | **`3.65×`** |
