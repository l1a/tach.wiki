# How It Works

`tach` is structured around two core goals: keep live telemetry collection off the UI thread with minimal unnecessary polling, and emit tear-free, smooth-scrolling terminal frames.

---

## Telemetry engine (`retch-sysinfo`)

All hardware discovery, live sampling, socket inspection, environment inspection, and PID-reuse-safe process signaling are provided by [`retch-sysinfo`](https://github.com/l1a/retch-sysinfo) (`0.3.12`, enabled with `default-features = false, features = ["live"]`).

---

## Dedicated `tach-collector` thread

At startup, `CollectorHandle::spawn` detects static hardware (`StaticHardware::detect()`), spawns a dedicated background thread named `tach-collector`, and constructs `LiveCollector` **inside** that thread.

> **Why inside the thread?** `retch-sysinfo`'s internal `DlGuard` holds a raw dynamic NVML library handle and is `!Send`, so `LiveCollector` must never cross thread boundaries.

Communication between UI and collector uses:

- `mpsc::Sender<CollectorCommand>` for control messages (`SetInterval`, `SetPaused`, `ForceRefresh`, `SetActiveTab`, `SetInspectTarget`, `SetEnvTarget`, `Shutdown`).
- `Arc<Mutex<Arc<TelemetryState>>>` to publish immutable snapshots atomically to the UI thread with minimal lock hold time.

The collector takes an initial baseline sample (`LiveMask::ALL`) and leaves chart history empty until the first warmed delta sample arrives, preventing `0.0` startup baselines from polluting CPU, network, or disk graphs.

---

## Tab-adaptive `LiveMask` polling

`adaptive_sample_mask` in `src/collector.rs` requests only the telemetry needed for the active tab and periodic slow ticks:

| Subsystem | When sampled |
|-----------|--------------|
| `CPU`, `MEMORY`, `GPU`, `DISK_IO`, `NET_IO`, `PRESSURE` | Always (keeps core wave graphs live across all tabs) |
| `NPU` | `GPU/NPU` tab (`3`) or slow tick |
| `PROCESSES` | `Overview` (`1`), `CPU` (`2`), `GPU/NPU` (`3`), `Processes` (`5`) |
| `GPU_PROCESSES` | `GPU/NPU` (`3`), `Processes` (`5`), or multi-GPU `Overview` (`1`) slow ticks |
| `FILESYSTEMS`, `SENSORS`, `BATTERY` | Slow ticks |

When you switch to a tab that needs a subsystem not covered by the last sample mask, `tach` forces an immediate refresh. On `Overview` and `GPU/NPU`, active GPU process lists are carried forward across unsampled ticks (matched by stable `card_id`) so tables do not flicker.

---

## Rendering pipeline

- **Atomic frames (`SyncCrosstermBackend`)**: every non-empty redraw is buffered and written inside a single DEC Mode 2026 synchronized update (`SYNC_START` .. `SYNC_END`). Empty frames and redundant cursor hides are suppressed, and startup clears via the backend without issuing `ESC[6n]` cursor-position queries.
- **Dirty-driven loop**: redraws run on telemetry updates, active bar/scale animations, and state-mutating input rather than busy-looping.
- **2×4 braille waves (`src/ui/widgets/braille_wave.rs`)**: fixed-window horizontal scrolling (`GraphScroll`), continuous `column_peak` endpoint joins, `\u{2800}` blank cells plus a trailing guard column (preventing terminal `<braille><space>` spillover holes on peak backsides), eased power-of-two `GraphScale` ceilings (tracked per pinned NIC/disk and pruned when devices disappear), and row-uniform HSL glow ramps (`derive_glow_ramp`).
- **3/8-height glow bars (`src/ui/widgets/glow_bar.rs`)**: solid `▃` bars with recessed dim tracks and truecolor sub-cell anti-aliased leading tips.
- **Shared chrome (`src/ui/widgets/chrome.rs`)**: borderless section headers with collision-free right-aligned slots, slim vertical scrollbars (`│` track / `┃` thumb), and overflow badges (`1–22/31 ↓`).

---

## PID-reuse safety

Every process action that targets a specific PID binds to `(pid, start_id)` — not just the bare PID integer:

- **Process Inspector**: `retch_sysinfo::inspect_process(pid, Some(start_id))` verifies identity before returning details, and `InspectedHistory` resets immediately whenever `(pid, start_id)` changes.
- **Environment viewer**: `inspect_process_env(pid, Some(start_id))` is sent on demand via `CollectorCommand::SetEnvTarget`, never polled in the background, sanitized for control characters, masked by default, and cleared on close or target/tab change.
- **Signaling (`K` / `x`)**: the signal modal retains `(pid, start_id)` so a recycled PID cannot accidentally receive a signal intended for an exited process.
