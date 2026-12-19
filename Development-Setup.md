# Development Setup

## Prerequisites

- Rust toolchain (2024 edition, installed via [rustup](https://rustup.rs/))
- [`just`](https://github.com/casey/just) (task runner and quality gates)
- Python 3 (offline check scripts and vendored helpers)
- `mandown` (only needed when editing `man/tach.1.md` and regenerating `man/tach.1`)

---

## Common `just` recipes

| Command | What it runs |
|---------|--------------|
| `just check` | Full offline gate: `fmt-check`, `lint`, `doc-check`, `standard-check`, `man-check`, `packaging-check`, `scripts-check`, `text-check`, `wip-check` |
| `just test` | All unit and `TestBackend` render tests (zero warnings required) |
| `just man` | Regenerate committed `man/tach.1` from `man/tach.1.md` (checked against `Cargo.toml` in both worktree and `HEAD`) |
| `just standard-check` | Self-tests for vendored `install_completions.py`, `install_man.py`, and `gate_conformance.py` |
| `just packaging-check` | Verifies `packaging/metadata.toml` zero-drift parity, `@SENTINEL@` templates, COPR/Scoop/DEB checks |
| `just scripts-check` | Runs offline Python helper self-tests |
| `just text-check` | Enforces LF line endings and rejects control characters |
| `just wip-check` | Checks local gitignored `WIP.md` formatting |
| `just open-pr` | Opens a PR through the repo gate (always preferred over bare `gh pr create`) |
| `just merge-pr` | Runs review/check verification and merges a PR |

Both `just check` and `just test` must pass with zero warnings before opening a PR.

---

## Source layout

```text
src/
├── lib.rs              # crate root, rustdoc icon URLs
├── main.rs             # CLI dispatch (completions, config commands, headless, TUI)
├── cli.rs              # clap parser & CompletionShell generation
├── config.rs           # TOML loading, include/include_optional, merge/check/print CLI
├── collector.rs        # tach-collector thread, adaptive LiveMask, InspectedHistory
├── history.rs          # RingSeries, GraphScroll, eased GraphScale ceilings
├── format.rs           # SI/binary rates, durations, sparklines, base64, OSC 52
├── app.rs              # event loop, input handling, headless --json/--jsonl
└── ui/
    ├── mod.rs          # layout, tab strip, SyncCrosstermBackend, modal wiring
    ├── theme/
    │   └── mod.rs      # 8 presets, ColorOverrides, parse_color, derive_glow_ramp
    ├── widgets/
    │   ├── braille_wave.rs
    │   ├── chrome.rs
    │   ├── core_grid.rs
    │   ├── glow_bar.rs
    │   ├── mem_bar.rs
    │   └── mod.rs
    └── views/
        ├── dashboard.rs  # Tab 1: Overview
        ├── cpu.rs        # Tab 2: CPU
        ├── gpu.rs        # Tab 3: GPU/NPU
        ├── io.rs         # Tab 4: Net/Disk
        ├── processes.rs  # Tab 5: Processes + Process Inspector + Signal modal
        ├── sensors.rs    # Tab 6: Sensors
        └── help.rs       # Tab- and mode-aware Help overlay
```

---

## Testing

Unit tests and `ratatui::backend::TestBackend` render tests live in `src/` and compile under the `lib` target (`[[bin]]` sets `test = false` so tests compile and run once):

- `138` tests on Unix (`137` on Windows) covering CLI parsing, config merging/validation, theme overrides, adaptive collector masks, braille wave continuity, glow bar rendering, 80×24 clipping/scroll badges, PSI visibility, multi-GPU stability, tree folding, filters, Process Inspector cards/env/sockets/yank, and tab-aware help bindings.

---

## Packaging & zero-drift rules

- **`packaging/metadata.toml`** is the single source of truth for descriptions, licenses, keywords, categories, topics, and COPR page text across Cargo, AUR, COPR, Homebrew, Scoop, DEB, `assets/tach.desktop`, `README.md`, and GitHub About (`just github-metadata`).
- **Template sentinels**: templates under `packaging/` use `@SENTINEL@` placeholders rendered by `scripts/render_packaging.py`. Never commit concrete versions or checksums, and never put literal `@TOKEN@` strings inside `#` comments.
- **Vendored helpers**: do not edit inside `# >>> COMMON` .. `# <<< COMMON` in `Justfile` or alter `install_completions.py`, `install_man.py`, `gate_conformance.py`, or `text_check.py` independently of sibling repositories.
- **Release & CI workflows**: Linux/Windows release builds run in `release.yml`, while macOS builds are decoupled into nightly/on-demand `ci-macos.yml` and `release-macos.yml` workflows. See [`docs/RELEASE.md`](https://github.com/l1a/tach/blob/main/docs/RELEASE.md) for the full release and verification checklist across all six channels.
- **Line endings**: `.gitattributes` pins `* text=auto eol=lf`. Never run `git clean -fdx` without excluding `target`, `WIP.md`, and `.claude`.
