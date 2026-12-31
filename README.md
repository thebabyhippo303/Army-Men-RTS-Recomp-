<div align="center">

<img src="launcher/icon.png" alt="Army Men: RTS emblem" width="128">

# Army Men: RTS

**Native static recompilation of *Army Men: RTS* (GameCube, USA · `GARE5H`) for Linux x86-64, Windows x64, and Android arm64**

[![License: GPL-3.0-only](https://img.shields.io/badge/license-GPL--3.0--only-blue.svg)](LICENSE)
[![Release: v0.1.3](https://img.shields.io/badge/Release-v0.1.3%20(Linux%20%2B%20Windows%20%2B%20Android)-brightgreen)](https://github.com/thebabyhippo303/Army-Men-RTS-Recomp-/releases/tag/v0.1.3)
[![Platform](https://img.shields.io/badge/platform-Linux%20x86--64%20%7C%20Windows%20x64%20%7C%20Android%20arm64-2f81f7.svg)](#quick-start)
[![Host: Kami-No-Shinden](https://img.shields.io/badge/host-Kami--No--Shinden%206d4b543-8957e5.svg)](https://github.com/thebabyhippo303/Kami-No-Shinden)
[![Lifter: Nimbus Lifter](https://img.shields.io/badge/lifter-Nimbus%20Lifter%2066c75eb-d29922.svg)](https://github.com/thebabyhippo303/Nimbus-Lifter)
[![Renderer: Eye of Providence](https://img.shields.io/badge/renderer-Eye%20of%20Providence%20v0.1.26-0e8a16.svg)](https://github.com/thebabyhippo303/eye-of-providence)
[![Visit nimbusrecomp.org](https://img.shields.io/badge/web-nimbusrecomp.org-ff69b4.svg)](https://nimbusrecomp.org)

</div>

---

> **Playability Status:** Mostly playable according to DecompBuddy standards. A finished playthrough has not been completed yet.

> **Android Touch Controls:** On-screen touch controls are available in every game on Android — and always have been — alongside Bluetooth/USB controllers and handheld rumble (`F1` / on-screen Eye button → **Controls**). Any source reporting on a week-old `v0.1.x` build as an official release or claiming touch controls are missing is fake news; nothing has been publicly announced outside our personal subreddit (~12 weekly visitors).

---

## Standalone Single-File Releases

This standalone release was built as a streamlined single-file port packaging system for **Linux x86-64 (`.run`)**, **Windows x64 (`.exe`)**, and **Android arm64 (`.apk`)**.

- **More efficient & lightweight:** each game ships as one self-contained standalone launcher instead of a full multi-console hub, with direct intake for `.iso`, `.gcm`, `.nkit.iso`, `.rvz`, `.wia`, `.ciso`, `.gcz`, `.zip`, `.7z`, and `.rar` discs.
- **Pre-built Aurora shader warmup:** ships with a verified initial Aurora shader pipeline table (`initial_pipeline_cache.db`, **25 pipelines**) precompiled at startup so shaders warm up before gameplay begins, while any unseen shaders still compile seamlessly on demand.
- **Same-day upgrades across every port:** because every title shares the same open packaging pipeline, once shader tooling or any new host, renderer, or launcher feature is integrated, **all ports can be updated together quickly** so every game receives the update together.

**Related standalone GameCube ports:**
[Beyblade VForce: Super Tournament Battle](https://github.com/thebabyhippo303/BeyBlade-VForce-GameCube-Recomp) (`GBTE70`) · [Darkened Skye](https://github.com/thebabyhippo303/Darkened-Sky-Recomp) (`GDQE7L`) · [Finding Nemo](https://github.com/thebabyhippo303/Finding-Nemo-Recomp) (`GNEE78`) · [Disney-Pixar Cars](https://github.com/thebabyhippo303/Cars-Recomp-GC-Bringup) (`GKJE78`) · [Hello Kitty Roller Rescue](https://github.com/thebabyhippo303/Hello-Kitty-Roller-Rescue-GC-Recomp) (`GH6EAF`) · [TMNT 3: Mutant Nightmare](https://github.com/thebabyhippo303/TMNT3-GC-RECOMP) (`G3QEA4`) · [Samurai Jack: The Shadow of Aku](https://github.com/thebabyhippo303/Samurai-Jack-The-Shadow-of-Aku-GC-Recomp) (`GJCE8P`) · [BIONICLE Heroes](https://github.com/thebabyhippo303/Bionicle-heros-recomp) (`GVHE4F`) · [Power Rangers: Dino Thunder](https://github.com/thebabyhippo303/Power-Rangers-Dino-Thunder-Recomp) (`GRUE78`) · [BIONICLE](https://github.com/thebabyhippo303/Bionicle-GC-Recomp) (`GVOE69`) · [Teenage Mutant Ninja Turtles (2003)](https://github.com/thebabyhippo303/TMNT-GC-RECOMP) (`GTFEA4`) · [Battalion Wars](https://github.com/thebabyhippo303/Batallion-Wars-recomp) (`G8WE01`) · [Army Men: RTS](https://github.com/thebabyhippo303/Army-Men-RTS-Recomp-) (`GARE5H`) · [Godzilla: Destroy All Monsters Melee](https://github.com/thebabyhippo303/Godzilla-KOAM-GC-Recomp) (`GZDE70`) · [Harvest Moon: A Wonderful Life](https://github.com/thebabyhippo303/Harvest-Moon-AWL-GC-RECOMP) (`GYWEE9`) · [TMNT 2: Battle Nexus](https://github.com/thebabyhippo303/TMNT2-GC-RECOMP) (`GNIEA4`) · [Dragon Ball Z: Sagas, Budokai & Budokai 2](https://github.com/thebabyhippo303/SAGAS-BK-BK2-RECOMP-Rebuilt-on-the-new-Dev-Stack-to-feed-the-other-ports-made-with-it-) (`GZEE70`/`GD7E70`/`GZ3E70`) · **[TNRP GameCube Vault](https://github.com/thebabyhippo303/TNRP-GameCube-Vault)** (all 19 games in one package)

---

A native static-recompilation port of **Army Men: RTS** (GameCube, USA, `GARE5H`) built with the TNRP method and part of **[nimbusrecomp.org](https://nimbusrecomp.org)**: the game's PowerPC code is translated ahead of time to C (**[Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter)**) and built natively for your system. A clean GPL-3.0 host (**[Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden)**) supplies guest RAM, Flipper device registers, timing and interrupts, controllers, memory card, disc I/O, and audio mixing, while **[Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence) (EoP)** renders graphics directly over Vulkan. There is no emulator and no interpreter anywhere in this project, and no fallback path.

> **No game code or assets are in this repository or in any release.** You must supply your own legally dumped disc of the USA release (`GARE5H`). The launcher checks the game ID and `main.dol` SHA-256 (`e6d2cdf3…e7db`) before launching.

[Quick Start](#quick-start) · [What's in v0.1.3](#whats-in-v013) · [Controls & Hotkeys](#controls--hotkeys) · [Building from Source](#building-from-source) · [License & Provenance](#license--provenance)

---

## Quick Start

### Prebuilt Launchers ([`v0.1.3` on Releases](https://github.com/thebabyhippo303/Army-Men-RTS-Recomp-/releases/tag/v0.1.3))

Download the standalone launcher for your platform, open it, pick your legally dumped USA `GARE5H` disc, and press **Play** — no coding or build toolchain required.

| Platform | Download (`v0.1.3`) | Size | How to run |
| :--- | :--- | ---: | :--- |
| **Linux x86-64** | [`army-men-rts-gare5h-linux-x86_64.run`](https://github.com/thebabyhippo303/Army-Men-RTS-Recomp-/releases/download/v0.1.3/army-men-rts-gare5h-linux-x86_64.run) | 120.6 MiB | `chmod +x army-men-rts-gare5h-linux-x86_64.run && ./army-men-rts-gare5h-linux-x86_64.run` |
| **Windows x64** | [`army-men-rts-gare5h-windows-x86_64.exe`](https://github.com/thebabyhippo303/Army-Men-RTS-Recomp-/releases/download/v0.1.3/army-men-rts-gare5h-windows-x86_64.exe) | 67.5 MiB | Double-click to launch |
| **Android arm64** | [`army-men-rts-gare5h-android-arm64.apk`](https://github.com/thebabyhippo303/Army-Men-RTS-Recomp-/releases/download/v0.1.3/army-men-rts-gare5h-android-arm64.apk) | 108.7 MiB | Install APK, choose your disc, and tap **Play** |
| **Checksums** | [`SHA256SUMS`](https://github.com/thebabyhippo303/Army-Men-RTS-Recomp-/releases/download/v0.1.3/SHA256SUMS) | — | Verify download integrity |

**Supported disc formats:** `.iso`, `.gcm`, `.nkit.iso`, `.rvz`, `.wia`, `.ciso`, `.gcz`, `.zip`, `.7z`, and `.rar` (including multi-part `.rar` archives on desktop).

---

## Real-Time AI (A.P.I.S)

Eye of Providence `v0.1.26` integrates **[A.P.I.S — Asynchronous Pyramid Inference Shaders](https://github.com/thebabyhippo303/A.P.I.S-Asynchronous-Pyramid-Inference-Shaders)** for zero-stall real-time 4× texture upscaling directly on the GPU:

- **APIS Scout V2.1 (4×):** lightweight embedded real-time upscaler (~380K folded FP16 parameters) tailored for handhelds, iGPUs, and everyday GPUs.
- **APIS Worker V2 (4×):** higher-quality embedded real-time upscaler (~4.09M folded FP16 parameters) tailored for discrete GPUs.
- **Async off-thread compute & HD-pack lock:** runs on a dedicated worker thread and secondary GPU device so gameplay holds target frame rate without stalls. Press **`F9`** (or open **`F1` → AI**) to cycle **Off → Scout V2.1 → Worker V2 → Off**. When an HD texture pack is loaded, live AI locks off automatically (`Off (HD pack loaded)`).
- **Alpha & format accuracy:** preserves specular/matte alpha masks, dual-IA8 alpha pairing, tiled Wrap/Mirror borders, and skips streaming FMV frames cleanly. See the [A.P.I.S repository](https://github.com/thebabyhippo303/A.P.I.S-Asynchronous-Pyramid-Inference-Shaders) for architecture details, visual comparisons, the technical write-up, and Pack Forge releases.

## What's in `v0.1.3`

- **Three platforms out of the box:** standalone packages for **Linux x86-64**, **Windows x64**, and **Android arm64**.
- **Rumble:** game vibration on controllers and Android handhelds at 33% strength by default; `F1` → Controls → Rumble switches it off or changes the strength.
- **Measured performance:** **132 FPS mean overall (0 slow seconds)** — **121 FPS** in movies and **133 FPS** in-game on integrated Intel Arc graphics.
- **Vulkan rendering (1×–6×):** Powered by [Eye of Providence `v0.1.26`](https://github.com/thebabyhippo303/eye-of-providence) with configurable internal resolution scaling, VSync, fullscreen, performance overlay (`F3`), and in-game menu (`F1`).
- **Saves & save states:** Memory card saves (with realistic EXI transfer timing in `Kami-No-Shinden 6d4b543`) and full-state save/load (`F5` / `F7` and `F1` menu).
- **HD texture packs:** Load custom texture packs directly through the launcher.

### Release Stack (`v0.1.3`)

| Component | Source | Revision |
| :--- | :--- | :--- |
| Host | [Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden) | `main @ 6d4b543` |
| Renderer | [Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence) | `v0.1.26` |
| Translator | [Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter) | `main @ 66c75eb` |

---

## Controls & Hotkeys

GameCube controllers and standard gamepads work out of the box.

| Key | Action |
| :--- | :--- |
| `F1` | Renderer menu (picture, scaling, performance, controls, save states) |
| `F3` | Performance overlay |
| `F5` / `F7` | Save state / load newest state |
| `F11` | Toggle fullscreen |

---

## Building from Source

See [`docs/BUILDING.md`](docs/BUILDING.md) for full build instructions using your own legally dumped `GARE5H` disc.

| Path | What it is |
| :--- | :--- |
| `build.py` | Builds from source with your own disc |
| `lift/` | Translation recipe (`profile.json`, `gx.json`) |
| `docs/` | Build instructions (`BUILDING.md`) |
| `launcher/` | Desktop launcher source for Linux and Windows |
| `android/` | Android application source |
| `packaging/`, `tools/` | Single-file packaging scripts |
| `versions.json` | Exact upstream revisions used for `v0.1.3` |

---

## License & Provenance

This repository is licensed under **GPL-3.0-only** ([`LICENSE`](LICENSE)). Third-party components and their licenses are listed in [`PROVENANCE.md`](PROVENANCE.md) with full license texts in [`LICENSES/`](LICENSES/).

No game code, assets, or copyrighted materials from *Army Men: RTS* are included. *Army Men: RTS* belongs to its respective rights holders, who are not affiliated with this project.
