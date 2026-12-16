# btop++ (Intel Battlemage & Disk I/O Fork)

A personal fork of [aristocratos/btop](https://github.com/aristocratos/btop) adding **Intel Arc Battlemage (`xe` driver) GPU support**, **GPU fan & per-process stats**, and a **per-process storage-layer disk I/O tracker & sorter** in the IO panel.

For general usage, themes, and full upstream documentation, see the original repository: **[github.com/aristocratos/btop](https://github.com/aristocratos/btop)**.

## What's New vs Upstream `btop`

| Area | Upstream `btop` | This Fork |
| :--- | :--- | :--- |
| **Intel Battlemage / `xe` GPUs** | `i915` / `intel_gpu_top` only | Native Linux `xe` driver collector (Arc B580, B570, Pro B60, Pro B50, etc.) via sysfs, hwmon, and DRM ioctl (`XE_IOCTL_DEVICE_QUERY`): GPU utilization, VRAM used/total, power draw (with TBP cap detection), temperature, and clock speeds |
| **GPU Fan & Per-Process Panel (`gpu-proc`)** | Not shown | Live **FAN RPM** meter and **top GPU processes** table (`PID`, `Name`, `GPU%`, `VRAM`) via DRM `fdinfo`, sortable by GPU% or VRAM |
| **Per-Process Disk I/O (`io-proc`)** | Single-process cumulative I/O in detailed view only | Live **`io-proc`** panel inside IO mode showing **cumulative bytes read/written** (since process start) and **current read/write speeds** per process |
| **Disk-Only Accounting** | — | Reads `/proc/<pid>/io` `read_bytes` and net `write_bytes - cancelled_write_bytes` only — strictly ignores virtual `rchar`/`wchar` (pipes, sockets, tmpfs, page-cache hits) |
| **Disk I/O Sorter & Layout** | — | Sort by `total`, `read`, `write`, `io/s`, `r/s`, or `w/s` (ascending/descending), with a full-height toggle (`I`) for systems with many mounts |

## New Keybindings

### Disk IO Mode (in the `mem` / `disks` box)
| Key | Action |
| :--- | :--- |
| `i` | Toggle IO mode (shows disk graphs + `io-proc`) |
| `I` | Expand `io-proc` across the entire `mem` / `disks` box (full width & height, ideal for small monitors) |
| `,` / `.` (or `<` / `>`) | Previous / next `io-proc` sort mode (`total`, `read`, `write`, `io/s`, `r/s`, `w/s`) |
| `S` | Reverse `io-proc` sort order |

*(All `io-proc` header controls — `I:full`, `S:rev`, `< sort >` — are also clickable with the mouse.)*

### GPU Panel
| Key | Action |
| :--- | :--- |
| `v` | Toggle `gpu-proc` sort between `gpu` (%) and `vram` |
| `R` | Reverse `gpu-proc` sort order |

## Build & Install (Linux)

```bash
make -j$(nproc)
install -m 755 bin/btop ~/.local/bin/btop
```

> **Tip for Disk I/O permissions:** Without root, Linux allows reading `/proc/<pid>/io` only for processes owned by your user. To include system/root processes in `io-proc`, run with `sudo` or grant `CAP_SYS_PTRACE`:
> ```bash
> sudo setcap cap_sys_ptrace+ep ~/.local/bin/btop
> ```

## License & Attribution

Licensed under the **Apache License, Version 2.0** — see [LICENSE](LICENSE).

- Original project: **Copyright 2021 Aristocratos** ([aristocratos/btop](https://github.com/aristocratos/btop)).
- Modifications (Intel `xe`/Battlemage GPU support, GPU fan & per-process panel, and per-process storage-layer disk I/O tracker/sorter): **Ilija Tatalovic (muxcore), 2026**.
- This is an independent fork and is not officially endorsed by the upstream author.
