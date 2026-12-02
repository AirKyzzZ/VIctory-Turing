<div align="center">

# VIctory-Turing

**Console-native PC runtime, tuned for the PCs most people actually own.**
RTX 20 series · 6 GB of VRAM · 16 GB of RAM

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](LICENSE)
[![Stars](https://img.shields.io/github/stars/AirKyzzZ/VIctory-Turing?style=flat-square&color=yellow)](https://github.com/AirKyzzZ/VIctory-Turing/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/AirKyzzZ/VIctory-Turing?style=flat-square)](https://github.com/AirKyzzZ/VIctory-Turing/commits/main)
[![Upstream](https://img.shields.io/badge/upstream-VIctory--NVIDIA-76b900?style=flat-square)](https://github.com/trustno1-coder/VIctory-NVIDIA)
<br>
![Target GPU](https://img.shields.io/badge/GPU-RTX%202060%206%20GB-76b900?style=flat-square&logo=nvidia&logoColor=white)
![RAM](https://img.shields.io/badge/RAM-16%20GB-informational?style=flat-square)
![OS](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=flat-square&logo=windows&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-1.98-b7410e?style=flat-square&logo=rust&logoColor=white)
![Status](https://img.shields.io/badge/open%20world-14%20fps%20%E2%86%92%2030-orange?style=flat-square)

[Quick start](#quick-start) · [Where it stands](#where-it-stands) · [What's tuned](#whats-tuned) · [Roadmap](#roadmap-to-30-fps) · [Contribute](#contribute)

</div>

---

VIctory runs an Xbox Series title's own x86-64 executable natively on Windows: no CPU emulation. Its console APIs
are reimplemented, its D3D12.X calls become PC D3D12 and its RDNA2 shaders are translated to DXIL when the title
creates them.

Upstream [VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) is tuned on big cards. **VIctory-Turing
is the same GPL-3.0 code, kept in sync with upstream, plus every fix that makes it run on a 6 GB / 16 GB PC**. They
are ported from other low-end forks or measured on one real RTX 2060 rig. You bring your own copy of the title;
nothing from the game is in this repository.

## Where it stands

Measured on an RTX 2060 6 GB, Ryzen 5 2600X, 16 GB of RAM and Windows 10, with the Series S profile and DLSS
performance.

```mermaid
xychart-beta
    title "Open world, frames per second (RTX 2060 6 GB, 16 GB RAM)"
    x-axis ["Stock upstream", "RAM fixes", "Port 1 off", "Target"]
    y-axis "fps" 0 --> 30
    bar [0, 8, 14, 30]
```

```mermaid
xychart-beta
    title "GPU work per frame, ms (lower is better, 30 fps = 33 ms)"
    x-axis ["Port 1 on", "Port 1 off", "Translator fixes", "Target"]
    y-axis "ms" 0 --> 140
    bar [133, 78, 71, 33]
```

| | Stock upstream | VIctory-Turing |
|---|---|---|
| World load | runs out of RAM, frames of 2-100 s | loads |
| Open world, steady | not reached | **14 fps** (74 ms a frame), no crash in 10+ min |
| With DLSS ultra performance + FSR 3 frame generation | | **26-29 fps on screen** (13-15 rendered) |
| VRAM | 5.7 GB, over the 5.1 GB budget | 4.8 GB |
| RAM left free in the world | none, constant paging | about 4 GB |
| What limits a frame | system RAM | GPU, 93 % busy across ~1,000 shader passes |

Playable, not smooth yet. Full numbers and the switches behind them: [TURING.md](TURING.md).

## Quick start

> [!IMPORTANT]
> On 16 GB of RAM, put the Windows page file on your **fastest SSD**, fixed at 32 GB or more. On a hard disk the same
> build ran at 0.05 fps; on an NVMe it plays.

1. **Get the tools**: [Rust](https://rustup.rs) (the pinned toolchain installs itself) and Visual Studio Build Tools.
2. **Build**
   ```powershell
   git clone https://github.com/AirKyzzZ/VIctory-Turing
   cd VIctory-Turing
   cargo build --release --locked -p victory
   .\Get-NVIDIA-DLSS.cmd          # DLSS, fetched from NVIDIA, not shipped here
   ```
3. **Play**
   ```powershell
   .\scripts\play-nvidia.ps1 -Exe '<your title exe>' -SeriesS -Dlss performance -Fps 30
   ```
   On a PC with up to 24 GB of RAM and a card of 6 GB or less, the launcher applies the tuned set below by itself.
   For smoother motion, add FSR 3 frame generation (works on RTX 20): run `.\Get-AMD-FSR.cmd` once, then add
   `-FrameGen -FgType fsr`. On the RTX 2060 that shows 24-25 fps from 12-13 rendered; input still responds at the
   rendered rate.
   `-Dlss ultraperformance` renders the scene at a third of the output (360p for 1080p): 77 -> 72 ms a frame on the
   2060, softer picture. Both together (`-Dlss ultraperformance -FrameGen -FgType fsr`): 13-15 fps rendered,
   **26-29 fps on screen** (median 27) in the open world.

> [!WARNING]
> Frame generation needs a decent base frame rate: from 12-15 fps rendered at 360p, FSR 3 shows ghosting and warped
> edges in motion (first real play session on the 2060). Prefer `-Dlss performance` if you use it, or leave it off
> while playing and judge for yourself.
   Override any of it with `-More @{ NAME = 'value' }`.
   On such PCs it also lowers the game's own graphics settings (draw distance, grass, small objects, particle shadows,
   water reflections, motion blur) before each start: about 10% faster on the RTX 2060, same picture.
   `-GameSettings medium` or `-GameSettings keep` changes that; the first original is kept as `settings.xml.original`.
4. **Close what you can** (browsers, Discord, launchers): every GB of RAM shows in the frame rate. RGB and
   motherboard tools count too: ASUS Armoury Crate's lighting helper alone took a quarter of a CPU core on the
   test PC.

> [!TIP]
> The title waits on its start screen: press <kbd>Enter</kbd> once the window shows.

## What's tuned

What the launcher sets on a PC with a 6 GB card and up to 24 GB of RAM:

| Switch | Value | Why |
|---|---|---|
| `VICTORY_PORT_CONSTANTS` | `0` | Renderer port 1 off: the card reads the title's buffers from VRAM, not over PCIe. **133 → 77 ms** of GPU a frame |
| `VICTORY_TEXTURE_BUDGET_MB` | `1500` | texture copies capped so the card stays under its budget |
| `VICTORY_INPLACE` / `_VIEW` | `3` / `2` | title memory read in place where it is one run: about 2 GB less RAM, no GPU cost |
| `VICTORY_WINDOW_KB` | `64` | finer windows over title memory, less copied: in play, freezes over 1 s 10 -> 2-3 |
| `VICTORY_WRITTEN_RANGE` | `1` | a title write drops only the copies it touches |
| `VICTORY_CARD_BUFFERS_MB` | `1400` | more title buffers in VRAM |
| `VICTORY_QUEUE_BATCH_MAX` / `RESIDENT_LATER` / `PROCESS_MEMORY` | `1024` / `1` / `0` | fewer lock rounds, no waits on residency, no memory walk every 5 s: CPU load 84 → 62 % |

Beyond upstream, in the code:

- **Weak buffer sweep** and **slot eviction under pressure**, so idle windows leave shared GPU memory
  ([VIctory-NVIDIA-Lite](https://github.com/Dipuuu111/VIctory-NVIDIA-Lite))
- **Spare floor** and **port limit** switches ([VIctory-RTX3050-4gb](https://github.com/ImTaneax/VIctory-RTX3050-4gb))
- **256 KiB windows** under 24 GiB of RAM and **written-range** tracking ([ScarlettPort](https://github.com/ZigZagBoi1/ScarlettPort))
- **Texture cap** and **staging RAM reserve**, opt-in ([Project-Echidna](https://github.com/fauxn9/Project-Echidna))
- **Placed-twin copies across BC families**, fixing "a host command list did not close" (upstream PR #4080)
- **Process memory line** that counts the NVIDIA driver's 32 MiB slabs (upstream PR #4204)

## How it works

```mermaid
flowchart LR
    exe["Title executable<br/>(your copy)"] --> loader["victory-loader<br/>map, bind, start"]
    loader -->|imports| hle["victory-hle<br/>console APIs"]
    hle -->|D3D12.X| gpu["victory-gpu<br/>host D3D12 + DLSS"]
    gpu -->|shader bytes| shader["victory-shader<br/>RDNA2 → DXIL"]
    shader <--> cache[("shader cache")]
    gpu --> card(["RTX 2060"])
```

The title's code runs natively. The work is in what it talks to: memory shared between CPU and GPU on a console is
split on a PC, and a 64-lane RDNA2 wave becomes two 32-lane NVIDIA warps. Details:
[docs/architecture.md](docs/architecture.md).

## Roadmap to 30 fps

- [x] World loads on 16 GB of RAM
- [x] Stable in the open world, no device loss
- [x] GPU stalls on reads over PCIe removed (8 → 13 fps)
- [x] Launcher detects a 6 GB / 16 GB PC and tunes itself
- [ ] Frame replay on the rig, to test translator changes in seconds instead of 12-minute runs
- [x] Cheaper legacy multiplies and 4-wide loads in the translator (78 → 71 ms of GPU a frame)
- [ ] Cheaper translated shaders on 32-lane NVIDIA warps (the remaining ~71 ms is spread across ~1,000 passes)
- [ ] Cut the CPU's frame preparation (55 ms) and list translation, which saturate a 6-core CPU
- [ ] Shorter world load, less paging
- [ ] **30 fps steady**

## Contribute

Testers on RTX 20 / 16 GB PCs are the most useful help right now. Open an
[issue](https://github.com/AirKyzzZ/VIctory-Turing/issues) with:

- your GPU, RAM, Windows version and where the page file lives
- the play log from `%LOCALAPPDATA%\victory\logs` (newest file)
- fps in the open world, and what you changed

Pull requests are welcome. Run `cargo xtask install-hooks` first: the asset policy refuses anything from the game
(no assets, dumps or screenshots in the repository, ever). See [AGENTS.md](AGENTS.md) for the codebase conventions.

## Credits

Built on [VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) and VIctory, with fixes from
[foxhound](https://github.com/readmet3xt-lab/foxhound),
[VIctory-NVIDIA-Lite](https://github.com/Dipuuu111/VIctory-NVIDIA-Lite),
[VIctory-RTX3050-4gb](https://github.com/ImTaneax/VIctory-RTX3050-4gb),
[ScarlettPort](https://github.com/ZigZagBoi1/ScarlettPort) and
[Project-Echidna](https://github.com/fauxn9/Project-Echidna). Every port keeps its author's credit in the code.
The upstream README, with frame generation, DLSS and troubleshooting notes, is in
[docs/README-upstream.md](docs/README-upstream.md).

Maintained by [@maximecodes](https://x.com/maximecodes).

## License

[GPL-3.0-or-later](LICENSE), as upstream. Not affiliated with Microsoft, NVIDIA or any publisher. Use it only with
software you own.
