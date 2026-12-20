<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/l1a/tach/main/assets/brand/tach-banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/l1a/tach/main/assets/brand/tach-banner-light.svg" />
    <img alt="tach" src="https://raw.githubusercontent.com/l1a/tach/main/assets/brand/tach-banner-dark.svg" width="520" />
  </picture>
</p>

# tach

**tach** is a pure-Rust terminal system monitor with braille wave graphs, mirrored I/O horizons, and animated glow bars — combining `btop`-class system depth with borderless chrome and live telemetry powered by [`retch-sysinfo`](https://github.com/l1a/retch-sysinfo).

## Demo

https://github.com/user-attachments/assets/1eedf2dd-28bf-45a8-a03b-b0014a4a8ca3

<p align="center">
  <img alt="tach Overview (tokyo-night theme)" src="https://raw.githubusercontent.com/l1a/tach/main/assets/brand/tach-overview.png" width="880" />
</p>

## Vibe coded

This project is vibe coded — written by AI (Claude and Gemini) with a human directing at a high level. The code compiles, the tests pass, and the tool runs daily across Linux, macOS, and Windows, though it has not been formally reviewed by a seasoned systems engineer.

**Real programmers are welcome.** If you spot something wrong, fragile, or un-idiomatic, please open an issue or a PR on [GitHub](https://github.com/l1a/tach).

---

## What is tach?

`tach` is a single-binary terminal monitor built on `retch-sysinfo` (`0.3.12`, `default-features = false, features = ["live"]`), `ratatui` `0.30`, and `crossterm` `0.29`. It tracks CPU, memory/ZRAM, GPU/NPU, network, disk, filesystems, processes, sockets, Linux Pressure Stall Information (PSI), thermals, fans, power draw, and battery status in six focused tabs — plus headless `--json` and `--jsonl` modes for scripts.

### Key features

- **Smooth braille wave graphs**: fixed-window 2×4 filled braille waves with eased power-of-two vertical scales, row-uniform HSL glow ramps, and embedded time-horizon axes (`2 min`, `1 min`, `30s`)
- **Mirrored dual-horizon I/O**: side-by-side Network (`TX` upper / `RX` lower in SI bits/s) and Disk (`READ` upper / `WRITE` lower in binary bytes/s) waves, toggleable to stacked mode with `m`, with per-NIC and per-disk pinning
- **Animated slim glow bars**: 3/8-height `▃` meters with recessed dim tracks and truecolor sub-cell anti-aliased leading tips across all tabs
- **Six focused views + Process Inspector**: `Overview`, `CPU`, `GPU/NPU`, `Net/Disk`, `Processes` (with collapsible tree view, field/negation filter, 9-column sorting, PID-reuse-safe signaling, and a full-tab Inspector with live sparklines, GPU/socket cards, opt-in masked environment viewer, and OSC 52 copy), and `Sensors`
- **Tab-adaptive polling**: skips heavy process and GPU-process scans when the active tab does not display them, keeping background overhead low while refreshing immediately on tab switch
- **Flexible theming & config**: 8 built-in presets (`none` default inheriting terminal bg/fg, plus `catppuccin-mocha`, `tokyo-night`, `nord`, `gruvbox`, `rose-pine`, `everforest`, and `ansi`), recursive `include`/`include_optional`, external TOML/Noctalia theme files, `[colors]` overrides, and full config management CLI flags
- **Headless JSON/NDJSON**: `--json` and `--jsonl` emit warmed snapshots with clean `EPIPE`/FIFO shutdown handling and never expose process environment variables

---

## Wiki pages

| Page | What it covers |
|------|----------------|
| [[Getting Started]] | Install across all 6 channels or from source, quick start, shell completions, desktop integration |
| [[Views and Controls]] | Per-tab walkthrough, Process Inspector, filtering, sorting, signaling, and keybindings |
| [[Configuration and Theming]] | Config paths, CLI management flags, all `config.toml` keys, includes, built-in and external themes |
| [[Headless and JSON]] | `--json`, `--jsonl`, `--count`, `jq` recipes, pipe hygiene, and privacy guarantees |
| [[How It Works]] | `tach-collector` thread, `LiveMask` adaptive polling, rendering pipeline, and PID-reuse safety |
| [[Troubleshooting]] | RAPL permissions, hybrid GPU badges, `GPU%` visibility, env viewer, OSC 52, macOS quarantine |
| [[Development Setup]] | Building, testing, `just` quality gates, source layout, and zero-drift packaging |

---

## Quick start

```sh
cargo install tach
tach
```

That is all it takes — no config file required. `cargo install` installs the binary only; see [[Getting Started]] for `.rpm`/`.deb` packages, AUR, COPR (`sudo dnf copr enable kentobias/tach`), Homebrew (`l1a/tach`), Scoop (`l1a/scoop-tach`), shell completions, and `man tach`.

Licensed **GPL-3.0-or-later**.
