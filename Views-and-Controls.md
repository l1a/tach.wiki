# Views and Controls

`tach` organizes live telemetry into six tabs (`1`–`6`), with a context- and tab-aware help overlay (`?` or `h`) and a status bar that always displays only the bindings active in the current tab or modal.

https://github.com/user-attachments/assets/1eedf2dd-28bf-45a8-a03b-b0014a4a8ca3

---

## Global Controls

| Key | Action |
|-----|--------|
| `1`–`6`, `Tab`, `Shift+Tab` | Switch tabs (`Overview`, `CPU`, `GPU/NPU`, `Net/Disk`, `Processes`, `Sensors`); clicking the tab strip also works |
| `Space` | Pause / resume live telemetry sampling |
| `+` / `=`, `-` | Speed up / slow down sampling interval by 200 ms (clamped to `200 ms`–`10 s`) |
| `T` | Cycle built-in themes (and back to any active custom or external theme) |
| `m` | Toggle mirrored dual-horizon / stacked I/O waves (`Overview` and `Net/Disk` tabs only) |
| `G` | Cycle / pin the featured GPU on `Overview` when multiple GPUs are present (`Esc` resets to Auto) |
| `r` | Force an immediate telemetry refresh (active on all tabs **except** `Processes`, where `r` reverses sort order) |
| `?`, `h` | Toggle the context- and tab-aware help overlay (`Esc` closes it) |
| `q`, `Ctrl-C` | Quit `tach` cleanly |

> **Note:** On small terminals (80 columns wide), the 2-row tab strip adapts its spacing so all six tabs (`Overview`, `CPU`, `GPU/NPU`, `Net/Disk`, `Processes`, `Sensors`) remain clickable without truncation.

---

## Tab 1 — Overview (`1`)

A unified snapshot designed for at-a-glance health checks:

<p align="center">
  <img alt="tach Overview (tokyo-night theme)" src="https://raw.githubusercontent.com/l1a/tach/main/assets/brand/tach-overview.png" width="880" />
</p>

- **CPU**: filled braille utilization wave with embedded time horizon (`2 min`, `1 min`, `30s`), optional right-aligned Linux PSI readout, and a P/E-aware per-core grid (the P/E badge legend is hidden on homogeneous CPUs).
- **Memory**: separated segmented memory bar (active, cached, buffers, slab, ZRAM/Swap) with compact `■` swatch legend, ZRAM badge, and optional Linux Memory PSI readout.
- **GPU**: featured GPU wave with slim VRAM bar above the wave and compact inline engine utilization readout. On hybrid systems, `tach` selects the best adapter automatically (non-suspended → busy `>= 1%` → active processes → lowest index), shows `[suspended]` for runtime-suspended integrated GPUs vs `[D3cold]` for discrete/unknown adapters, and keeps engine/VRAM rows steady across suspend cycles. Press `G` to cycle/pin a specific GPU (`Esc` resets to Auto; persist via `overview_gpu` in `config.toml`).
- **Network & Disk I/O**: side-by-side **Network left** (SI bit rates: `bps`/`Kbps`/`Mbps`/`Gbps`) and **Disk right** (binary byte rates: `B/s`/`KiB/s`/`MiB/s`) separated by a 1-column gutter. Both panels follow any active NIC/disk pins configured on `Net/Disk` or in `config.toml`, show `★` markers on pinned rows, and switch between mirrored dual-horizon and stacked modes with `m`. Linux Disk PSI appears right-aligned on the Disk header when available.
- **Top Processes**: summary process table; press `Enter` to jump to `5 Processes`.

Linux PSI values are severity-colored (`< 5%` green/good, `>= 5%` yellow/warn, `>= 25%` red/crit) with readable neutral labels and are omitted when PSI is unavailable.

---

## Tab 2 — CPU (`2`)

- **Breakdown waves**: user, sys, and iowait braille wave panels.
- **Summary metrics**: load average, uptime, RAPL power draw (when readable), and right-aligned Linux CPU PSI triplet (`10s/60s/300s`).
- **Core matrix**: per-logical-core glow bars, clock speeds (MHz), and P/E badges where applicable.
- **Mini Top Processes**: shown automatically below `Cores` when all logical cores fit unclipped plus a 1-row gap and at least 5 rows remain. Press `Enter` to jump to `5 Processes`.

---

## Tab 3 — GPU/NPU (`3`)

- **Per-GPU cards**: utilization and VRAM braille waves (keyed stably by `card_id` so history and active driver names survive D3cold udev fallbacks), per-engine utilization bars (`GFX`, `Compute`, `Copy`, `Video`, `Renderer`, etc.), clocks, temperature, power draw, memory bus busy%, and `[suspended]` / `[D3cold]` badges.
- **GPU Processes table**: shown at a stable height once active GPU processes have been observed (showing a `0 active` placeholder when momentarily idle). Joins active non-suspended adapters plus runtime-suspended integrated GPUs (retaining alive PIDs at `0.0%` while discrete D3cold adapters remain excluded).
- **NPU & Battery**: live NPU utilization wave and telemetry (when present) plus battery status and electricals.

| Key | Action (when active GPU processes are shown) |
|-----|----------------------------------------------|
| `j` / `Down`, `k` / `Up`, `PgUp` / `PgDn`, `Ctrl-U` / `Ctrl-D`, `Home` / `End` | Select a GPU process row (click and scroll wheel supported) |
| `s` / `>` (`S` / `<`), `Left` / `Right`, `R` | Cycle or reverse sort column (`GPU%`, `VRAM`, `CPU%`, `PID`, `COMMAND`; clicking a header also sorts) |
| `Enter`, `i` | Jump to `5 Processes` and open the Process Inspector for that PID (expanding collapsed ancestors and clearing any blocking filter) |

---

## Tab 4 — Net/Disk (`4`)

Consistent with `Overview`, **Network sits on the left** and **Disk sits on the right**:

- **Network**: mirrored `TX` (upper) / `RX` (lower) wave in SI bits/sec, plus a scrollable `Interfaces` pane priority-ordered by activity, traffic, and link speed ahead of idle virtual links (showing packet rates, errors, and link speed).
- **Disk I/O**: mirrored `READ` (upper) / `WRITE` (lower) wave in binary bytes/sec with right-aligned Linux I/O PSI triplet, plus scrollable `Devices` (IOPS, `busy%`) and `Filesystems` (glow bars) panes.
- **Scroll focus & badges**: overflowing panes show slim vertical scrollbars (`│` track / `┃` thumb) and right-aligned badges (`1–22/31 ↓`). When multiple panes overflow, the focused pane's badge shows a leading `● ` dot.

| Key | Action |
|-----|--------|
| `j` / `Down`, `k` / `Up`, `PgUp` / `PgDn`, `Ctrl-U` / `Ctrl-D`, `Home` / `End` | Scroll the focused overflowing pane (mouse wheel targets the pane under the cursor directly) |
| `Left` / `Right`, `[` / `]`, or click | Move scroll focus between `Interfaces`, `Devices`, and `Filesystems` |
| `n` / `d` / click row | Cycle or toggle pinning a specific network interface (`n`) or disk device (`d`) to drive both `Net/Disk` and `Overview` wave panels (`★` marks the pinned row) |
| `Esc` | Reset both NIC and disk pins back to aggregate view |
| `m` | Toggle mirrored dual-horizon / stacked I/O waves |

---

## Tab 5 — Processes (`5`)

### Table view

Displays all live processes in either flat table or collapsible tree view (`t`). Columns are `PID`, `USER`, `S`, `CPU%`, width-gated `GPU%` (shown automatically at terminal widths `>= 96` when GPU processes exist, or forced via `g`), `MEM%`/`RSS`, `IO/s`, fixed-width compact `UP` (`<= 8` chars so tree connectors stay vertically aligned), and `COMMAND`.

| Key | Action |
|-----|--------|
| `j` / `Down`, `k` / `Up`, `PgUp` / `PgDn`, `Ctrl-U` / `Ctrl-D`, `Home` / `End` | Move row selection (click and wheel supported) |
| `/` | Enter live filter mode (`Enter` keeps filter, `Backspace` deletes, `Esc` clears and exits) |
| `t` | Toggle tree / flat view |
| `z`, `Z` | In unfiltered tree view: `z` collapses/expands the selected parent's subtree (`▸ ... [+N]`); `Z` toggles all parent subtrees |
| `s` / `>` (`S` / `<`), `Left` / `Right` | Cycle sort column forward/backward across visible columns (click any header to sort directly; `s`/`S` skips `GPU%` when hidden) |
| `c`, `g`, `M`, `p`, `u`, `U`, `n`, `d` | Sort directly by CPU, GPU, Memory, PID, User, Uptime, Name, or Disk I/O (repeating the active key reverses order) |
| `r`, `R` | Reverse sort direction |
| `i`, `Enter` | Open the full-tab Process Inspector for the selected process |
| `K`, `x` | Open the PID-reuse-safe signal confirmation modal (`j`/`k` or `Up`/`Down` to choose signal, `Enter` to send, `Esc`/`q` to cancel) |

#### Live filter syntax (`/`)

- Tokens separated by whitespace are combined with **AND**.
- Prefix any token with `!` to negate it.
- Supported field prefixes: `user:` / `u:`, `pid:`, `state:` / `s:`, and `cmd:` / `name:`.
- Unrecognized `key:value` tokens fall back to literal substring matching.

Example filters:

- `user:root !kworker` — root processes excluding `kworker`
- `state:R cpu` — running processes matching `cpu`
- `pid:1234` — match PID `1234`

### Process Inspector (`i` / `Enter`)

A full-tab detail view backed by on-demand, PID-reuse-safe `retch_sysinfo::inspect_process(pid, Some(start_id))`:

- **3-row continuity strip** (at height `>= 16`): switch processes with `←`/`→`, `[`/`]`, or strip click/wheel without leaving the Inspector.
- **Responsive card grid**: 2-column borderless card grid when content width is `>= 94` columns; single scrollable column when narrower.
- **Base cards**: Identity (including Linux `Unit` and `Container` badges when present), Scheduling/CPU, Memory/faults/OOM, Disk I/O & FDs/handles, Lineage & direct-children subtree totals, and Paths/wrapped command line.
- **Inline `Trend` sparklines**: bounded 40-sample live sparklines for CPU, RSS, and I/O (shown once `>= 2` samples have been collected for the inspected process).
- **Conditional `GPU` card**: adapter, context kind, animated `GPU%` bar, `VRAM` bar, and up to 4 per-engine bars (omitted for non-GPU PIDs).
- **Conditional `Network & Sockets` card**: active TCP/TCP6/UDP/UDP6 endpoints with semantic state colors (up to 32 rows + summary) and Unix socket count (omitted when empty).
- **Opt-in `Environment` viewer (`e` / `v`)**: fetches process environment variables once per open via PID-reuse-safe `inspect_process_env(pid, Some(start_id))`. Never polled automatically, never included in `--json`/`--jsonl`, sanitized for control characters, and automatically cleared when you close the Inspector or switch process/tab. Sensitive keys/values are masked by default; `v` toggles revealing or re-masking them.
- **Inspector filtering (`/`)**: filters `Network & Sockets` rows and `Environment` variables. Masked secret values are **never** matched until revealed with `v`. First `Esc` clears the filter; second `Esc` closes the Inspector.
- **OSC 52 clipboard copy (`y` / `Y`)**: `y` copies the command line; `Y` copies a compact metadata summary (PID, name, user, optional unit/container/cwd, and command line — never environment variables). Capped at `65,536` bytes on a UTF-8 char boundary.

| Key | Action (inside Process Inspector) |
|-----|-----------------------------------|
| `Esc`, `i`, `Enter` | Close Inspector (`Esc` clears an active Inspector filter first) |
| `j` / `Down`, `k` / `Up`, `PgUp` / `PgDn`, `Ctrl-U` / `Ctrl-D`, `Home` / `End` | Scroll the Inspector pane (wheel supported) |
| `Left` / `Right`, `[` / `]` | Switch to previous / next process (or click/wheel the top continuity strip) |
| `/` | Filter sockets and environment variables |
| `e` | Toggle on-demand Environment viewer (masked by default) |
| `v` | Reveal / re-mask sensitive environment values (when Environment viewer is open) |
| `y`, `Y` | Copy command line (`y`) or summary (`Y`) via OSC 52 |
| `s` / `>` (`S` / `<`), `c`/`g`/`M`/`p`/`u`/`U`/`n`/`d`, `r`/`R` | Change or reverse process sort order while keeping the Inspector open |
| `K`, `x` | Open the PID-reuse-safe signal dialog for the inspected process |

---

## Tab 6 — Sensors (`6`)

- **Thermal groups**: grouped temperature readings with vertical sparklines and warning/critical thresholds. Duplicate labels are collapsed to a single column when `chip == label`.
- **Fans**: RPM glow bars.
- **Power**: RAPL / hwmon power draw rails (when readable).
- **Battery**: charge percentage, wattage, and human-readable state (including `Not charging`).

| Key | Action |
|-----|--------|
| `j` / `Down`, `k` / `Up`, `PgUp` / `PgDn`, `Ctrl-U` / `Ctrl-D`, `Home` / `End` | Scroll sensor groups (mouse scroll wheel supported) |
