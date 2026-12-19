# Configuration and Theming

`tach` works out of the box with no configuration file. When you want persistent defaults, includes, or custom themes, everything lives in a single TOML file (`config.toml`). CLI flags always override configuration file values.

---

## Config file location

`tach` resolves its config and themes directories via the platform standard (`dirs::config_dir()`):

| Platform | Config file | External themes directory |
|----------|-------------|---------------------------|
| Linux | `$XDG_CONFIG_HOME/tach/config.toml` (default `~/.config/tach/config.toml`) | `$XDG_CONFIG_HOME/tach/themes/` |
| macOS | `~/Library/Application Support/tach/config.toml` | `~/Library/Application Support/tach/themes/` |
| Windows | `%APPDATA%\tach\config.toml` | `%APPDATA%\tach\themes\` |

Pass `--config <PATH>` to load an alternate config file. A missing default `config.toml` is silently ignored and built-in defaults are used.

---

## Config management CLI

All config management commands execute before entering raw terminal mode:

```sh
tach --generate-config            # print fully-commented default config.toml to stdout
tach --write-config               # write defaults to default path (overwrites existing file)
tach --write-config /path/to.toml # write defaults to an explicit path
tach --merge-config               # add missing options as comments without losing edits
tach --print-config               # show resolved path, include chain, effective settings, warnings
tach --print-config --json        # machine-readable JSON report
tach --check-config               # validate config + CLI options (exits non-zero on error/warning)
tach --check-config --json        # machine-readable validation report on success
```

Key behavior:

- `--merge-config` is idempotent and comment-preserving: it creates the default config if missing, and otherwise inserts missing top-level key blocks **above the first active `[table]` header**. Avoid writing other option names followed by `=` inside comments, because `--merge-config` treats any commented `key =` line as already present.
- `--print-config` and `--check-config` trace the full `include`/`include_optional` chain, list theme search directories, and emit Levenshtein *"did you mean …?"* suggestions for unrecognized top-level or `[colors]` keys.

---

## Top-level keys

All 17 top-level keys are optional:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `include` | string or string[] | *(none)* | Required TOML file(s) merged before this file. Relative paths resolve against the declaring file. Missing files error. |
| `include_optional` | string or string[] | *(none)* | Optional TOML file(s) merged before this file. Missing files are skipped silently; invalid TOML still errors. |
| `theme` | string | `"none"` | Built-in preset name, `"custom"`, external theme name under `tach/themes/`, or path to a `.toml` theme file. |
| `theme_file` | string (path) | *(none)* | Path to a standalone TOML theme file (flat keys or `[colors]` table). Relative paths resolve against the declaring config file. |
| `interval_ms` | integer | `1000` | Sampling interval in milliseconds (clamped to `200..=10000`). CLI: `-i` / `--interval`. |
| `tab` | string | `"overview"` | Initial tab name or `"1"`–`"6"`. Accepts `gpu`, `npu`, `gpu-npu`, `io`, `net`, `disk`, `net/disk`, `net-disk`, `disk/net`, `disk-net`, `processes`, `sensors`. CLI: `-t` / `--tab`. |
| `mirrored` | boolean | `true` | Render Network and Disk I/O waves as mirrored dual-horizon panels. CLI: `--mirrored` / `--stacked`. |
| `no_color` | boolean | `false` | Disable ANSI colors (also enabled automatically when `NO_COLOR` is non-empty). CLI: `--no-color`. |
| `include_fuse` | boolean | `false` | Include `fuse.*` filesystems in disk usage telemetry. CLI: `--include-fuse`. |
| `include_loopback` | boolean | `false` | Include loopback (`lo` / `lo0`) interfaces in network telemetry. CLI: `--include-loopback`. |
| `history_len` | integer | `120` | Rolling history sample buffer length for wave graphs (clamped to `30..=600`). |
| `process_sort` | string | `"cpu"` | Default sort column on `Processes`: `"pid"`, `"user"`, `"state"`, `"cpu"`, `"gpu"`, `"memory"`, `"disk_io"`, `"uptime"`, or `"name"`. |
| `process_sort_desc` | boolean | *(column default)* | Override the default sort direction for `process_sort`. |
| `process_tree` | boolean | `false` | Start the `Processes` tab in tree view instead of flat table view. |
| `overview_gpu` | string | `"auto"` | Featured GPU on `Overview`: `"auto"`, adapter index, `card_id`, or name substring. |
| `net_interface` | string | `"all"` | Pin Network waves to one interface name (`"all"` for aggregate traffic). |
| `disk_device` | string | `"all"` | Pin Disk I/O waves to one device name (`"all"` for aggregate throughput). |

Also accepts the `[colors]` table (alias: `[custom_theme]`, described below). Do not define both `[colors]` and `[custom_theme]` in the same merged config — `tach` rejects that as an error.

---

## Includes (`include` and `include_optional`)

`include` and `include_optional` let you split shared defaults or auto-generated desktop palettes (for example, Noctalia themes) out of your main `config.toml`:

- Relative paths resolve against the directory of the file that declared the include.
- Included files merge before the declaring file's own keys, so local settings always win.
- Nesting depth is capped at **8 levels** (the root file is depth 0).
- Each config, include, or theme file is capped at **1 MiB**.
- Include cycles are detected and rejected.
- `include_optional` silently skips missing files, while directories, permission errors, and invalid TOML still fail loudly.

```toml
include_optional = "themes/noctalia.toml"
theme = "none" # fallback if themes/noctalia.toml is absent

interval_ms = 500
process_sort = "cpu"
process_tree = true
```

---

## Theming

### Built-in themes

`tach` ships with **8** built-in themes. Press `T` inside `tach` to cycle through them live (including cycling back to any active custom or external theme):

| Theme name | Accepted aliases | Notes |
|------------|------------------|-------|
| `none` *(default)* | `terminal`, `default` | Inherits terminal default background/foreground (`Color::Reset`) with 16-color ANSI accents, underlined table headers, and reversed row selection |
| `catppuccin-mocha` | `catppuccin`, `mocha` | Dark pastel truecolor preset |
| `tokyo-night` | `tokyonight`, `tokyo` | Cool dark blue/cyan truecolor preset |
| `nord` | — | Arctic muted slate truecolor preset |
| `gruvbox` | — | Warm retro dark truecolor preset |
| `rose-pine` | `rosepine`, `rose` | Soft warm dusk truecolor preset |
| `everforest` | — | Low-contrast green/warm dark preset |
| `ansi` | `16`, `muted` | 16-color ANSI palette preset |

Setting `NO_COLOR` to any non-empty value (or passing `--no-color` / `no_color = true`) disables ANSI colors completely.

### External theme files

You can load standalone TOML theme files from any of three places:

1. Place `<name>.toml` in `$XDG_CONFIG_HOME/tach/themes/` and pass `--theme <name>` (or `theme = "<name>"`).
2. Pass an explicit path via `--theme /path/to/theme.toml` or set `theme_file = "themes/my-theme.toml"`.
3. Pull it in via `include_optional = "themes/noctalia.toml"` so desktop palette generators can overwrite just the theme file without touching your main `config.toml`.

External theme files may define color keys either at the top level (flat) or nested under `[colors]` (alias `[custom_theme]`).

### `[colors]` override keys

Every semantic role in `Theme` can be overridden inline inside `[colors]` (alias `[custom_theme]`):

| Category | Keys |
|----------|------|
| Metadata | `name`, `base` |
| Chrome & text | `bg`, `surface`, `fg`, `fg_muted`, `fg_dim`, `rule`, `accent` |
| CPU | `cpu`, `cpu_sys`, `cpu_iowait` |
| Memory | `mem_active`, `mem_cached`, `mem_buffers`, `mem_slab`, `mem_zram` |
| GPU | `gpu`, `vram` |
| Network & Disk | `net_rx`, `net_tx`, `disk_r`, `disk_w` |
| Status & selection | `good`, `warn`, `crit`, `selection_bg`, `selection_fg` |

Accepted color values:

- 6-digit hex: `"#89dceb"`
- 3-digit hex: `"#8dc"`
- Named ANSI colors (e.g. `"cyan"`, `"bright_blue"`)
- `"reset"` (terminal default)
- 256-color palette indices

`derive_glow_ramp` automatically computes matching 5-stop HSL glow ramps for waves and bars, adapting ramp brightness cleanly for light backgrounds as well as dark ones.

Example inline override:

```toml
[colors]
name = "my-mocha"
base = "catppuccin-mocha"
bg = "reset"
accent = "#89dceb"
```
