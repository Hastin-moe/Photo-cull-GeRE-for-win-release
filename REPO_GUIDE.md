# Repository Guide (`Photo-cull-GeRE-for-win-release`)

This public repository stores **documentation, architecture whitepapers, Windows multi-camera benchmarks, porting guides, and future Windows Release binaries** for **`PhotocullGeRE for Windows`**.

## Repository Separation

| Repository | Visibility | Purpose |
| --- | :-: | --- |
| **[`Hastin-moe/Photo-cull-GeRE-for-win-release`](https://github.com/Hastin-moe/Photo-cull-GeRE-for-win-release)** *(this repo)* | Public | Public-facing Windows documentation, architecture whitepaper, real-hardware RTX benchmark reports, porting notes, and future Windows Release archives. Contains **zero proprietary source code**, **zero GPLv3 code**, and **zero secrets/passcodes**. |
| **[`Hastin-moe/Photo-cull-GeRE-for-win-srs`](https://github.com/Hastin-moe/Photo-cull-GeRE-for-win-srs)** *(private Windows source repo)* | Private | Windows host compatibility layer (`win_host_compat/`), Windows environment/benchmark harnesses, and (once merged) the Windows main application source code & packaging specs. |
| **[`Hastin-moe/Photo-cull-GeRE`](https://github.com/Hastin-moe/Photo-cull-GeRE)** | Public | Flagship Apple Silicon (`macOS arm64`) documentation & Pre-A releases (`Pre-A-GeRE-G2`). |
| `Hastin-moe/Photo-cull-GeRE-src` | Private | Flagship Apple Silicon (`macOS arm64`) main application source code. |
| **[`Hastin-moe/Photo-cull-GeRE-film`](https://github.com/Hastin-moe/Photo-cull-GeRE-film/tree/win-cuda-port)** | Public (GPLv3) | Independent Spectral Film Lab plugin (`1.0-beta-GeRE`, powered by `spektrafilm`), licensed under GNU GPL v3.0 or later and strictly process-isolated via Protocol v1.1. Windows + NVIDIA CUDA support lives on its dedicated [`win-cuda-port`](https://github.com/Hastin-moe/Photo-cull-GeRE-film/tree/win-cuda-port) branch. |

## Directory Overview

| Path | Description |
| --- | --- |
| `README.md` | Windows edition overview, Mac vs. Windows architecture comparison, and milestone status |
| `ARCHITECTURE.md` | Windows 11 hybrid P/E-core, CuPy CUDA, Edge WebView2, and Protocol v1.1 architecture whitepaper |
| `CHANGELOG.md` | Windows development milestones, verified metrics, and audited color-science fixes |
| `LICENSE` | Proprietary license notice and GPLv3 Mere Aggregation boundary statement |
| `docs/BENCHMARK_WIN.md` | Full non-AI multi-camera benchmark report (913 originals / 23.49 GB across Leica, Sony, Panasonic) |
| `docs/FILM_LAB_CUDA.md` | Companion `Photo-cull-GeRE-film` Windows + CUDA port architecture, 53/53 `--real` parity, and audited 4:4:4/4:2:2/4:2:0 color pipeline |
| `docs/PORTING_GUIDE.md` | Complete macOS → Windows subsystem porting map and file-level modification breakdown |
| `docs/WORKLOG.md` | Windows engineering worklog, test verification matrix, and re-run checklist |
