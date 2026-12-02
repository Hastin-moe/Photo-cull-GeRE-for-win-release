# PhotocullGeRE for Windows — System Architecture Whitepaper

- **Project**: `PhotocullGeRE for Windows` (`Photo-cull-GeRE-for-win`)
- **Platform**: Windows 11 (`x86_64`, `CPython 3.13.18` + `CuPy CUDA 12.9` + `ONNX Runtime GPU` + `pywebview / Edge WebView2`)
- **Configuration Isolation**: Independent namespace `~/.photo-cull-gere/` (discovers external GPLv3 plugins via `~/.photo-cull/plugins/*.json` and sibling/installed `plugin-manifest.json` bundles)

---

## 1. Design Goals & Hardware Topology

The Windows architecture mirrors every hardware-routing principle of the Apple Silicon `GeRE` whitepaper while adapting natively to modern Windows PCs (hybrid Intel Core P/E-core CPUs + discrete NVIDIA RTX GPUs + NTFS/ReFS storage):

1. **Hybrid CPU P/E-Core Scheduling (`W0–W3`)**:
   - Uses Win32 `GetLogicalProcessorInformationEx(RelationProcessorCore)` to inspect per-core `EfficiencyClass` and build exact affinity bitmasks (`p_core_mask` vs. `e_core_mask`), routing compute-intensive decoding/Laplacian pools to P-cores (`THREAD_PRIORITY_ABOVE_NORMAL`) and background XMP/archiving I/O to E-cores (`THREAD_PRIORITY_BELOW_NORMAL`).
   - Verified on Intel Core i9-13900KF: automatically detects **8 P-cores / 16T (`EfficiencyClass=1`, mask `0x0000ffff`)** and **16 E-cores / 16T (`EfficiencyClass=0`, mask `0xffff0000`)**.
2. **Self-Contained NVIDIA CUDA Compute (`CuPy` + `NVRTC` + `cuFFT`)**:
   - Bundles pip-distributed CUDA 12.9 runtime libraries (`nvidia-cuda-runtime-cu12`, `nvidia-cuda-nvrtc-cu12`, `nvidia-cublas-cu12`, `nvidia-cufft-cu12`, `nvidia-curand-cu12`, `nvidia-cudnn-cu12`) registered automatically at interpreter startup via `sitecustomize.py` — **zero standalone CUDA Toolkit required**.
   - Powers both the main darkroom fused 3D LUT export (`win_accel_cuda.py`) and the companion Film Lab's unified GPU engine (`accel/xp.py` + 3 custom CUDA `RawKernel`s).
3. **Edge WebView2 Native Desktop Host (`pywebview`)**:
   - Replaces macOS `PyObjC` + `WKWebView` with `pywebview` (`edgechromium`), inheriting ANGLE D3D11/Vulkan WebGL2 `RGBA16F` floating-point texture acceleration so the entire zero-build `web/` frontend runs unmodified at 60fps.
4. **DIT-Grade Camera Card (`DCIM`) Safety**:
   - Resolves Windows drive-root volume labels via Win32 `GetVolumeInformationW` (fixing `Path("E:\\").name == ""` collisions), blocks any writes to `DCIM` cards (`CameraCardWriteProtectedError`), redirects reports/edits off-card, and archives companion `VIDEO/` clips (`.MOV/.MP4/.BRAW/.R3D/.MXF`) via same-volume NTFS hardlinks (non-DCIM) or forced `shutil.copy2` (DCIM).

---

## 2. Full-Stack Windows Topology

```mermaid
flowchart TB
    subgraph Host["Windows 11 Native Desktop Host (win_desktop.py · pywebview)"]
        WV["Microsoft Edge WebView2 (ANGLE WebGL2 RGBA16F)<br/>STA Native Folder Picker · Close-Guard · JS Bridge"]
    end

    subgraph Frontend["Zero-Build Cross-Platform Frontend (web/)"]
        SH["Unified Shell (Ctrl+1 / Ctrl+2 / Ctrl+3 · 5 Languages)"]
        CU["Culling & Native Studio Review"]
        ED["WebGL2 60fps RGBA16F Darkroom (gl-canvas.js)"]
        PL["GPLv3 Sandboxed Plugin Slot (Protocol v1.1)<br/>Photo-cull-GeRE-film Isolated Process (CREATE_NO_WINDOW)"]
    end

    subgraph Gateway["Single-Port Local Gateway (Python 3.13.18)"]
        HD["HTTP REST /api/* · SSE /api/events · Binary /api/edit/texture<br/>Protocol v1.1 Windows Plugin Discovery (win_plugins.py)"]
    end

    subgraph Engine["Windows Heterogeneous Engine (win_host_compat/)"]
        HW["win_hw.py<br/>GetLogicalProcessorInformationEx (W0-W3)<br/>GlobalMemoryStatusEx Pressure · gere-busy.json"]
        CL["Local Culling & DIT Archive (win_archive.py)<br/>P-Core 2400px Decode & Vectorized Laplacian · ORT CUDA<br/>E-Core Parallel XMP · Win32 Volume DCIM Guard & VIDEO Archive"]
        EG["win_accel_cuda.py (CuPy NVRTC Fused CUDA Kernel)<br/>Direct uint16 Upload · VRAM-Cached 33³ 3D LUT<br/>GPU-Side uint8/uint16 Quantization (max Δ = 8e-6, PSNR 107 dB)"]
    end

    WV --> SH
    SH --> CU & ED
    SH -. "postMessage / 127.0.0.1 HTTP (GPLv3 Isolated)" .-> PL
    CU & ED <--> HD
    HD --> HW & CL & EG
```

---

## 3. Four-Tier Adaptive Hardware Profiles (`W0–W3`)

| Tier | Mac Equivalent | System RAM & VRAM | Culling Budget | P-Core Workers | E-Core Workers | Export Pipeline |
| :-: | :-: | :--- | :-: | :-: | :-: | :-: |
| **W0** | `S0` | `≤ 10 GB RAM` | **1.28 GB** | `2–3` | `2` | `1` (anti-swap lock) |
| **W1** | `S1` | `11–20 GB RAM` (or `< 6 GB VRAM`) | **3.20 GB** | `4–6` | `4` | `2` |
| **W2** | `S2` | `21–40 GB RAM` (≥ 8 GB VRAM) | **5.50 GB** | `6–8` | `6` | `3` |
| **W3** | `S3` | `≥ 41 GB RAM` (≥ 12 GB VRAM) | **9.50 GB** | `8–12` | `8` | `3` |

### Memory Pressure Gating (`MemoryBroker`)
- Reads Win32 `GlobalMemoryStatusEx` (`dwMemoryLoad`):
  - `NORMAL` (`< 85%`): full tier budget & workers;
  - `WARN` (`85% – 92%`): retains 80% budget & scaled multi-core workers;
  - `CRITICAL` (`≥ 93%`): clamps concurrency to 1 slot, runs GC, and releases CuPy VRAM pool (`free_all_blocks()`).
- Coordinates cross-process high-load pauses via atomic `~/.photo-cull-gere/apps/gere-busy.json` leases (100% compatible with `Photo-cull-GeRE-film`'s `peer_busy()` check).

---

## 4. Darkroom CUDA Pipeline (`win_accel_cuda.py`)

Single fused NVRTC CUDA kernel executing per-pixel in linear ProPhoto RGB:
1. Direct `uint16` host-to-GPU upload (`1/65535` normalized on GPU);
2. Exposure EV multiplier + RGB white-balance gains;
3. Smooth $C^1$ highlight roll-off (`tanh` knee compression);
4. Radial lens vignette;
5. VRAM-cached Bradford D50→D65 linear ProPhoto → linear sRGB `3×3` matrix;
6. Exact IEC 61966-2-1 sRGB OETF;
7. VRAM-cached 1D tone curve LUT + VRAM-cached 33³ `.cube` 3D LUT trilinear interpolation;
8. GPU-side `uint8` / `uint16` quantization prior to PCIe readback (cutting transfer bandwidth `2×–4×`).

Verified accuracy against `float64` CPU reference on real 50–60 MP camera RAWs: **`max Δ = 0.000008`** (`uint16`), **`PSNR = 107.12 – 107.27 dB`**.

---

## 5. Protocol v1.1 Cross-Process Plugin Boundary (GPLv3 Mere Aggregation)

- `PhotocullGeRE for Windows` contains **zero** GPLv3 / `spektrafilm` / `photo-cull-film` imports or source code.
- `win_plugins.py` discovers independent plugins by merging:
  1. `~/.photo-cull/plugins/*.json` (user-registered manifests);
  2. Sibling directories of the host executable, `%LOCALAPPDATA%\Programs\*/plugin-manifest.json`, and `%ProgramFiles%\*/plugin-manifest.json`.
- Launches plugins silently with `subprocess.CREATE_NO_WINDOW`, expands portable `~` and `%ENV%` paths, and communicates exclusively via `127.0.0.1` HTTP (`/ping`, `/api/perf`, `/api/open`, `/api/batch`, `/api/view/sync`) and `window.postMessage`.
