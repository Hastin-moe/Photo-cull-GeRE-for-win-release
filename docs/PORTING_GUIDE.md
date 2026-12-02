# macOS (`Apple Silicon`) → Windows 11 (`x86_64 + RTX CUDA`) Porting Guide

This guide documents the complete subsystem mapping between the flagship macOS Apple Silicon edition (`Photo-cull-GeRE`) and the Windows 11 edition (`Photo-cull-GeRE-for-win`).

---

## 1. Cross-Platform Assets (~75% Reusable Directly)

- **Single-Port Gateway & Contracts**: `/shell`, `/cull`, `/edit`, SSE `/api/events`, binary `/api/edit/texture`, `/api/view/sync`, Protocol v1.1 plugin JSON contract.
- **Zero-Build Frontend (`web/`)**: Unified shell, spring-animated Flow Cards, native DOM Studio Review, WebGL2 `RGBA16F` linear ProPhoto darkroom shader (`gl-canvas.js`), Film Lab UI, and 5-language localization (`en`, `zh-CN`, `zh-TW`, `ja`, `ko`). Only shortcut glyphs (`⌘` → `Ctrl`) adapt per platform.
- **Core Scientific & Imaging Stack**: All 54 Python 3.13 packages (`numpy`, `scipy`, `colour-science`, `scikit-image`, `numba`, `OpenImageIO`, `pyfftw`, `rawpy`, `exiv2`, `lensfunpy`, `Pillow`, `pillow-heif`, `opencv-python`, `exifread`, `spektrafilm`) ship native `win_amd64` `cp313` binary wheels.

---

## 2. macOS-Exclusive Layers Replaced on Windows (~25%)

| Layer | macOS (`Photo-cull-GeRE`) | Windows Replacement (`win_host_compat` / `win-cuda-port`) |
| --- | --- | --- |
| **Desktop Host** | `PyObjC` + Apple `WKWebView` | `pywebview` (`edgechromium` / Edge WebView2) + STA folder dialog + close-guard |
| **Hardware Probing & QoS** | `sysctl`, `ioreg`, `pthread_set_qos_class_self_np`, `vm_pressure` | Win32 `GetLogicalProcessorInformationEx` (`EfficiencyClass` P/E masks), `SetThreadPriority` + `SetThreadAffinityMask`, `GlobalMemoryStatusEx` (`NORMAL/WARN/CRITICAL`), `psutil`, `CuPy` VRAM probe |
| **Darkroom GPU Export** | `MLX Metal` (`accel_metal.py`) | `CuPy` NVRTC fused CUDA kernel (`win_accel_cuda.py`) with VRAM-cached 3D LUT & GPU-side quantization |
| **Film Lab GPU Engine** | `MLX Metal` (`mx_ops.py`, `kernels.py`, `chroma_nr.py`, `diffusion.py`) | Unified `accel/xp.py` + 3 CUDA `RawKernel`s + `cuFFT` + `cp.get_default_memory_pool().free_all_blocks()` |
| **Face / Eye AI Detection** | Apple Vision (16-core ANE) + YuNet | `onnxruntime-gpu` (`CUDAExecutionProvider` / `TensorrtExecutionProvider`) + YuNet / eye landmarks |
| **System Imaging & Export** | Quartz `ImageIO`, `CIRAWFilter`, Apple Adaptive HDR HEIF | `rawpy` + `OpenCV`/`Pillow` linear-light pipeline + `pillow-heif` (10-bit SDR HEIF) + `exiv2` + `OpenImageIO` (`.exr`); Adaptive HDR HEIF disabled on non-Darwin |
| **Card Safety & Video Archive** | `/Volumes/<Card>/DCIM` + APFS `clonefile` | Win32 `GetVolumeInformationW` volume-label `DCIM` tag + same-volume NTFS `os.link` (non-DCIM) / forced `shutil.copy2` (DCIM) |
| **Plugin Discovery & Launch** | `/Applications/*.app/Contents/Resources/plugin-manifest.json` | Sibling / `%LOCALAPPDATA%\Programs\` / `%ProgramFiles%\` `*/plugin-manifest.json` + `~/.photo-cull/plugins/*.json`, launched with `CREATE_NO_WINDOW` |
| **Packaging** | PyInstaller `.app` + `iconutil` `.icns` + `install_name_tool` + `codesign` | PyInstaller `--onedir --noconsole` `.exe` + `.ico` (`tools/build_win_app.py`) + portable `plugin-manifest.json` |

---

## 3. Windows-Specific Pitfalls Caught & Fixed

1. **64 GB RAM Misdetected as 8 GB Clamp**: Linux `/proc/meminfo` fallback returned `0` on Windows, silently triggering M1 8 GB memory limits (`budget=0.35`, `pipeline=1`). Fixed via `psutil` + `GlobalMemoryStatusEx`.
2. **Drive-Root `DCIM` Tag Collision**: `Path("E:\\").name` is `""` on Windows (unlike `/Volumes/SONY`), collapsing all camera cards into `"card"`. Fixed via Win32 `GetVolumeInformationW` + drive-letter fallback.
3. **HTTP Worker-Thread `tkinter` Deadlock**: Replaced `tkinter.filedialog` inside HTTP handler threads with a `CREATE_NO_WINDOW` STA PowerShell `FolderBrowserDialog` subprocess.
4. **OpenCV Implicit EXIF Rotation**: `cv2.imdecode(..., IMREAD_COLOR)` auto-rotates JPEGs, causing double-rotation when paired with post-resize EXIF transposition. Fixed via `IMREAD_COLOR | IMREAD_IGNORE_ORIENTATION`.
5. **Self-Contained CUDA 12.9 Without System Toolkit**: Registered pip-installed `site-packages/nvidia/*/bin` DLLs automatically via `.venv\Lib\site-packages\sitecustomize.py` so `CuPy` NVRTC & `ONNX Runtime GPU` work out-of-the-box with only an NVIDIA display driver.
