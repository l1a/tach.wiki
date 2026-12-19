# Troubleshooting

## RAPL power readings are missing on Linux

Linux restricts `/sys/class/powercap/intel-rapl*` energy counters to root by default (mitigating power side-channel attacks). When those files are unreadable, `tach` omits the RAPL power readout rather than showing `0 W` or failing.

If you want unprivileged access on a personal workstation, grant read access to a dedicated group (for example, `powercap-readers`) via a udev rule, add your user to that group, and start a new login session.

---

## Hybrid laptops show `[suspended]` or `[D3cold]` on a GPU

This is normal runtime power management, not an error:

- **`[suspended]`**: an integrated GPU is currently runtime-suspended. On `3 GPU/NPU`, alive client PIDs are retained at `0.0%` alongside the last known VRAM so the table does not jump on idle cycles.
- **`[D3cold]`**: a discrete (or unknown-kind) GPU is powered off in D3cold. `tach` preserves its `card_id`-keyed history and active driver name across D3cold udev fallbacks, while excluding it from active GPU process rows.

On `1 Overview`, `tach` picks the featured GPU automatically (non-suspended → busy `>= 1%` → active processes → lowest index). Press `G` to cycle/pin a specific GPU (`Esc` resets to Auto), or persist it with `overview_gpu` in `config.toml`.

---

## `GPU%` column is hidden on `5 Processes`

The `GPU%` column is width-gated to keep `5 Processes` readable on narrow terminals:

- It appears automatically when terminal width is `>= 96` columns **and** at least one GPU process is active.
- Press `g` to sort by GPU and force the column visible regardless of activity.

Platform support for per-process GPU telemetry (provided by `retch-sysinfo`):

- **Linux**: DRM `fdinfo` (e.g. `i915`/`xe`/`amdgpu`) and NVML (NVIDIA).
- **Windows**: WDDM `D3DKMT` and NVML.
- **macOS**: `IOAccelerator` `IOUserClient`.

---

## Process Inspector `Environment` shows `Unavailable`

The on-demand environment viewer (`e`) reads the target process's environment block using PID-reuse-safe `inspect_process_env(pid, Some(start_id))`. It displays `Unavailable` when:

- The process belongs to another user (and `tach` is running unprivileged).
- The target is a kernel thread or has restricted `ptrace`/proc permissions.
- The process exited or its PID was reused before the read completed.

---

## `y` / `Y` (OSC 52 clipboard copy) does not update my clipboard

`tach` copies command lines (`y`) and summaries (`Y`) by emitting an OSC 52 terminal escape sequence (`\x1b]52;c;<base64>\x07`, capped at `65,536` bytes on a UTF-8 char boundary). It never copies environment variables.

If nothing appears in your clipboard:

- Verify your terminal emulator supports OSC 52 clipboard writes.
- Inside `tmux`, enable clipboard passthrough in `~/.tmux.conf`:

```tmux
set -s set-clipboard on
```

---

## macOS: binary is quarantined or Homebrew refuses the tap

### Direct GitHub Release download

Prebuilt macOS release binaries are not code-signed or notarized. If Gatekeeper blocks a downloaded tarball binary:

```sh
xattr -dr com.apple.quarantine /path/to/tach
```

### Homebrew 6.0+ tap error

If `brew tap l1a/tach` prints `invalid syntax in tap!`, trust the tap first:

```sh
brew trust l1a/tach
brew tap l1a/tach
brew install tach
```

---

## Colors look wrong or washed out

- By default `tach` uses `theme = "none"`, inheriting your terminal's default background and foreground with 16-color ANSI accents.
- For full truecolor glow ramps and themed panels, try `tach --theme catppuccin-mocha` or `tach --theme tokyo-night`, or press `T` live to cycle presets.
- Make sure `NO_COLOR` is unset if you expect colors, and verify your terminal sets truecolor support (`COLORTERM=truecolor`) when using hex themes.

---

## Missing `fuse.*` mounts or loopback (`lo` / `lo0`) interfaces

Both are excluded by default to avoid noisy or slow pseudo-entries. Opt in with flags or `config.toml`:

```sh
tach --include-fuse --include-loopback
```

Or in `config.toml`:

```toml
include_fuse = true
include_loopback = true
```
