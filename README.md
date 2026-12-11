# KTaskManager

[![Build & Release](https://github.com/Laster-dev/KTaskManager/actions/workflows/release.yml/badge.svg)](https://github.com/Laster-dev/KTaskManager/actions/workflows/release.yml)
[![Latest Release](https://img.shields.io/github/v/release/Laster-dev/KTaskManager?include_prereleases&label=Release)](https://github.com/Laster-dev/KTaskManager/releases)

A modern Windows 11-style task manager built with **C++20** and [**KerneTile / KTUI**](https://github.com/Laster-dev/KerneTile): a single, fully native executable with zero exceptions (`/EHs-c-`), zero RTTI (`/GR-`), and no VC++ Redistributable dependency — combining an extremely small binary with deep system control.

[中文文档](README-zh.md)

## Features

- **Processes**: app grouping and process-tree views, live heat-mapped CPU / memory / disk / ETW per-process network usage, Efficiency Mode, hold `Ctrl` to freeze sorting, custom column selection with persisted column widths, a process inspector (modules / handles / threads / command line with deep detail), wait-chain analysis, and dump file creation.
- **Performance**: real-time CPU (overall and logical-core views, with kernel time overlay), memory, disk, network, GPU (multi-engine grid / focus / list views) and battery graphs, plus a compact summary view mode.
- **App history**: talks directly to the native Windows `srumapi.dll` (`SruUpdateStats` / `SruQueryStats`) for millisecond-level reads of CPU time and network usage identical to the system Task Manager, and stays bidirectionally in sync with its "Delete usage history" point.
- **Startup apps / Users / Details / Services / Connections**:
  - Enable/disable and delete startup entries; last BIOS time display;
  - Aggregated resource usage per user session; disconnect / sign out;
  - A details table with 40+ optional columns, plus priority / affinity / suspend-resume control;
  - Start, stop and restart Windows services, change their startup type, with native service icons;
  - Live TCP/UDP (IPv4/IPv6) connection monitoring and one-click TCP connection termination.
- **Run new task (full-privilege launch)**:
  - Editable history dropdown wired bidirectionally to the system `Win+R` history (`RunMRU`), Enter to launch directly;
  - Five privilege levels: **Low Integrity**, **Standard user (Medium)**, **Administrator**, **SYSTEM** and **TrustedInstaller** — including dropping privileges to start a low/standard-integrity process even when KTaskManager itself runs as administrator.
- **System integration and experience**:
  - One-click **replace the system Task Manager** from settings (IFEO `taskmgr.exe`, taking over `Ctrl+Shift+Esc` and the taskbar entry), while keeping a one-click way to **open the native Task Manager**;
  - Single-instance mutex behavior (launching again wakes and foregrounds the existing window, working across UIPI);
  - Minimize to system tray, always-on-top toggle, dark/light Fluent 2 themes with Mica / MicaAlt backdrops, and a file-lock inspector (Restart Manager).

## Shortcuts

| Shortcut | Action |
| --- | --- |
| `F5` | Refresh all sampled data immediately |
| `Ctrl + F` | Focus the top global search box |
| `Alt + N` | Open the "Create new task" dialog |
| `Space` | Pause / resume live data updates |
| `Ctrl` (hold) | Freeze sorting in the Processes / Details lists |

## Download

Get `KTaskManager-windows-x64.exe` from [GitHub Releases](https://github.com/Laster-dev/KTaskManager/releases) and double-click to run — no runtime libraries required.

## Building from source

### Requirements

- Windows 10 / 11 (x64)
- Visual Studio 2022 / 2026 (with Desktop development with C++ and the Windows SDK)
- CMake ≥ 3.20, Ninja

### 1. Minimum-size build (Clang-CL `-Oz` + Full LTO + Hybrid CRT, matching CI releases)

Run from a Visual Studio Developer Command Prompt (`x64`):

```bat
cmake -B build-rel -G Ninja -DCMAKE_BUILD_TYPE=Release ^
  -DBUILD_TESTING=OFF -DKTM_BUILD_CLI=OFF ^
  -DCMAKE_CXX_COMPILER=clang-cl.exe ^
  -DCMAKE_LINKER=lld-link.exe ^
  -DCMAKE_AR=llvm-lib.exe
cmake --build build-rel --target KTaskManager --parallel
```

### 2. Build with the MSVC CMake preset (includes CLI and unit tests)

```bat
cmake --preset win-msvc-release
cmake --build --preset win-msvc-release
ctest --preset win-msvc-release --output-on-failure
```

## Architecture overview

- `core/` (`ktm_core`): exception-free, RTTI-free pure-logic Windows kernel sampling and control layer (NT API / PDH / DXGI / ETW / SRUM / SCM / Restart Manager / WTS / token privilege management).
- `ui/` (`KTaskManager`): native desktop UI and tray host built on KerneTile & KTUI (Fluent 2 / Mica / dirty-tile raster pipeline).
- `cli/` (`ktm_cli`): command-line diagnostics and sampling verification tool.
- `tests/`: unit tests, live sampling tests and controller sandbox tests.
