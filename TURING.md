# VIctory-Turing

VIctory-NVIDIA tuned for low-end PCs: RTX 20 series, 6 GB of VRAM, 16 GB of RAM. Same GPL-3.0 code as upstream
[trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA), kept in sync with it, plus fixes
ported from other low-end forks and our own. Bring your own copy of the title; nothing from the game is in this repo.

## Where it stands

Measured on one PC: RTX 2060 6 GB (driver 566.14), Ryzen 5 2600X, 16 GB RAM, Windows 10, Series S profile, DLSS
performance.

| | stock upstream | VIctory-Turing |
|---|---|---|
| world load | runs out of RAM, frames of 2-100 s | loads |
| process memory at the world load | 17-18 GB | about 15 GB |
| VRAM | 5.7 GB, over the 5.1 GB budget | 4.0-4.6 GB |
| opening, steady | not reached | 7-9 fps for 20 min, no crash |
| bottleneck | system RAM | GPU (95-100 % busy) |

Not playable yet. The GPU now spends about 130 ms a frame on the title's own passes; the next work is making those
cheaper on Turing.

## Before you run it on 16 GB of RAM

1. Put the Windows page file on your fastest SSD, fixed at 32 GB or more. On a hard disk the same build ran at about
   0.05 fps; on an NVMe the opening reached 4-9 fps while still paging.
2. Close what you can (browsers, Discord, launchers): every GB counts.
3. Run `scripts\play-nvidia.ps1 -Exe <your exe> -SeriesS -Dlss performance -Fps 30`. On 16 GB of RAM with a card of
   6 GB or less it applies the set below by itself; `-More @{NAME='value'}` overrides any of it.

| switch | value | what it does |
|---|---|---|
| `VICTORY_TEXTURE_BUDGET_MB` | 1500 | keeps texture copies under a hard cap so the card stays under budget |
| `VICTORY_INPLACE`, `VICTORY_INPLACE_VIEW` | 3, 2 | title memory read in place instead of copied where it is one run |
| `VICTORY_PORT_CONSTANTS`, `VICTORY_PORT_LIMIT_GB` | 1, 1024 | renderer port 1 on, above 4 GiB too |
| `VICTORY_WINDOW_KB` | 256 | copies of title memory on a 256 KiB grid |
| `VICTORY_WRITTEN_RANGE` | 1 | a title write drops only the refreshed copies it meets |

## What is in it beyond upstream

- Buffer sweep keeps weak references, so idle windows are no longer pinned in shared GPU memory
  (from [VIctory-NVIDIA-Lite](https://github.com/Dipuuu111/VIctory-NVIDIA-Lite) `0aca5809`).
- Idle windows kept only by descriptor slots let go under memory pressure, `VICTORY_L0_SLOT_EVICT` (from the same).
- `VICTORY_SPARE_FLOOR`: scratch chunks are not freed and remade under pressure
  (from [VIctory-RTX3050-4gb](https://github.com/ImTaneax/VIctory-RTX3050-4gb)).
- `VICTORY_PORT_LIMIT_GB`: renderer port 1 above 4 GiB (from the same).
- 256 KiB windows by default under 24 GiB of RAM, `VICTORY_WRITTEN_RANGE`
  (from [ScarlettPort](https://github.com/ZigZagBoi1/ScarlettPort) `3c0553e`, `77f518f`).
- Placed-twin copies across BC format families through a buffer, fixing "a host command list did not close"
  (upstream PR #4080 by ShalakZ, not merged upstream yet).
- The process memory line counts the 32 MiB slabs the NVIDIA driver allocates and no longer counts the title's
  section views as named private bytes (upstream PR #4204).

Every port keeps its author's credit in the code. Testers on RTX 20 / 16 GB PCs and contributors are welcome: open an
issue with your log from `%LOCALAPPDATA%\victory\logs`.
