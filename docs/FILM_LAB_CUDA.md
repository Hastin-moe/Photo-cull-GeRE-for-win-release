# Companion Plugin: `Photo-cull-GeRE-film` Windows + NVIDIA CUDA Port (GPLv3)

**`Photo-cull-GeRE-film`** (`1.0-beta-GeRE`, licensed under **GNU GPL v3.0 or later**, powered by [`spektrafilm`](https://github.com/andreavolpato/spektrafilm) by Andrea Volpato) remains a strictly independent, process-isolated repository at **[`Hastin-moe/Photo-cull-GeRE-film`](https://github.com/Hastin-moe/Photo-cull-GeRE-film)**. Its Windows + NVIDIA CUDA support is developed on the dedicated `win-cuda-port` branch while keeping Apple Silicon MLX Metal support 100% intact.

---

## 1. Unified Metal + CUDA GPU Backend (`accel/xp.py`)

Instead of forking a separate Windows codebase, a lightweight GPU array facade (`photo_cull_film/accel/xp.py`) automatically routes array operations to:
- **`mlx.core` (`metal`)** on Apple Silicon (`macOS arm64`);
- **`cupy` (`cuda`)** on Windows / Linux NVIDIA GPUs;
- **Multiprocess `spektrafilm` + `numba` (`cpu`)** when no supported GPU is present.

All 3 custom Metal kernels were ported 1:1 to NVRTC CUDA `RawKernel`s (`kernels.py` & `chroma_nr.py`), preserving identical bit-level hash constants (`lowbias32`), modal IIR poles, and bilateral filter weights:
1. **`pcf_iir_cols`**: 3-pole modal Young–van Vliet IIR Gaussian (`< 1e-5` vs `float32` modal reference).
2. **`pcf_poisson` & `pcf_emulsion`**: Counter-based Knuth/PTRS & fixed-emulsion quantile grain samplers (`> 99.9%` exact match vs Numba reference; distribution mean & variance verified on 200k samples).
3. **`pcf_chroma_bilateral_1d`**: 5-tap two-scale à-trous luma-guided joint bilateral RAW chroma denoiser (`< 1e-4` vs NumPy reference, `< 1e-3` isoluminant red/green edge bleed, `-70.1%` high-frequency chroma noise on real `.RW2`).

Optical diffusion filters (`diffusion.py`) execute natively via **`cuFFT`** (`cp.fft.rfft2` / `irfft2`, matching `scipy` `float64` reference to `< 1e-6`).

---

## 2. Numerical Parity Verification (`53/53` `--real` Tests Passed on RTX 4090)

| Test Suite | RTX 4090 CUDA Verified Metrics | Threshold | Status |
| --- | --- | --- | :-: |
| Core Operators (Gauss / Interp / 2D LUT / CAM16-UCS) | `< 1e-5 ~ 3e-5` | `< 2e-5 ~ 3e-5` | **PASS** |
| Full Pipeline (`Portra`, `Velvia`, `Vision3 500T+2383`, `4×5`) | 16-bit `p99 = 2.37–3.96`, `max = 3.14–7.62`; 8-bit exact **`99.73%–99.85%`** | `p99 ≤ 6`, `max ≤ 20`, 8-bit `≥ 99.5%` | **PASS** |
| All 5 Processing Tiers (Sport / Street / Portrait / Landscape / Darkroom) | 16-bit `p99 = 3.19`, `max = 5.96`; 8-bit exact **`99.84%`** | All tiers within bounds | **PASS** |
| Sport `97³` Fast 3D LUT | Build **`19–35 ms`**; 8-bit exact `98.2%–99.85%` (`max diff = 1`) | `max diff ≤ 1` | **PASS** |
| Optical Diffusion (`cuFFT` vs `scipy`) | Kernel `< 1e-6`; `pro_mist` `p99 = 3.14`, `cinebloom` `p99 = 3.18` | `< 1e-6`, `p99 ≤ 6` | **PASS** |
| Wide-Gamut Outputs (Display P3 / Adobe RGB) | P3 `p99 = 0.07` (`max 0.23`); Adobe `p99 = 0.50` (`max 10.34`) | `p99 ≤ 6`, `max ≤ 40` | **PASS** |
| Band Invariance, Loupe Tile Parity & Disk Cache | Bit-exact (`np.array_equal`) | Zero drift | **PASS** |

---

## 3. Color-Science Audited Preview Pipeline & Selectable `4:4:4 / 4:2:2 / 4:2:0`

- **Selectable Chroma Subsampling (`444` / `422` / `420`)**:
  - Supported across `export.py` (8-bit JPEG `subsampling=0/1/2` and 10-bit HEIF `chroma=444/422/420`), `session.py:thumbnail()` (isolated cache hash per subsampling), `server.py` (`/api/thumb`, `/api/export`, `/api/export/batch`), and the 5-language Darkroom Export UI (default **`4:4:4`** lossless chroma).
- **Audited Curve-Aware `float32` Linear-Light Preview Scaling (`session.py`)**:
  - Full-resolution decode (removed lossy `im.draft()` DCT truncation);
  - Exact ICC description parsing via `PIL.ImageCms.getProfileDescription()` (prevents Adobe-copyrighted sRGB/Display P3 profiles from being misclassified as Adobe RGB) + EXIF SubIFD `ColorSpace=2` auto-detection with automatic `icc.get("adobe")` attachment;
  - Proper handling of `8-bit sRGB TIFF` (no double-gamma washout), `linear ProPhoto 16/32-bit TIFF & OpenImageIO .exr` (Bradford ProPhoto→sRGB matrix applied), `mode="P"` palette PNGs, and `mode="CMYK"` JPEGs;
  - Analytical `float32` OETF on the downsized preview (eliminates `code 1 → 0` shadow quantization collapse seen with uniform 16-bit LUTs on Adobe RGB; exact `0..255` lossless round-trip across sRGB, Adobe RGB, and ProPhoto);
  - Ratio-adaptive linear-light filtering (`INTER_AREA` / `BOX` for `ratio ≥ 2.0`, `INTER_CUBIC` / `BICUBIC` for `1.0 < ratio < 2.0`), `cv2.IMREAD_IGNORE_ORIENTATION` + post-resize lossless EXIF permutation (bit-exact across Orientations `1..8`).
