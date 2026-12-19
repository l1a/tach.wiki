# Getting Started

## Prerequisites

- **Prebuilt binaries / packages**: none — `tach` runs as a single self-contained binary on Linux, macOS, and Windows.
- **Building from source**: Rust toolchain (2024 edition via [rustup](https://rustup.rs/)), plus [`just`](https://github.com/casey/just) and Python 3 if you want the recipes that also install the man page and shell completions (see [From source](#from-source)).

---

## Install

`tach` is distributed across six release channels. Every channel tracks the same `packaging/metadata.toml` source of truth.

### From crates.io

```sh
cargo install tach
```

You can also install a prebuilt release binary via [`cargo-binstall`](https://github.com/cargo-bins/cargo-binstall) (configured under `[package.metadata.binstall]` in `Cargo.toml`):

```sh
cargo binstall tach
```

Note that `cargo install` installs the **binary only** — no man page or shell completions. Generate completions directly with `tach --completions <shell>`, or use a distro package or [From source](#from-source).

To update an existing crates.io install later, use `cargo install-update` or `cargo install --locked tach` (avoid `just install` on top of a crates.io install, because it overwrites registry tracking in `~/.cargo/.crates.toml`).

### Prebuilt `.rpm` and `.deb` packages (GitHub Releases)

Prebuilt `.rpm` packages (AlmaLinux 9+, Fedora, RHEL 9+, `x86_64` and `aarch64`) and `.deb` packages (Ubuntu 22.04+, Debian 12+, `amd64` and `arm64`) are attached to [GitHub Releases](https://github.com/l1a/tach/releases):

```sh
# Fedora, RHEL 9+, AlmaLinux, Rocky Linux
sudo dnf install ./tach-<version>-1.<arch>.rpm

# Debian 12+, Ubuntu 22.04+
sudo apt install ./tach_<version>-1_<arch>.deb
```

Both packages install:

- `/usr/bin/tach`
- manual page `tach.1` (`man tach`)
- shell completions for bash, zsh, fish, and nushell
- Linux desktop entry `tach.desktop` (`Terminal=true`)
- hicolor icons (`tach.svg` scalable and `tach.png` 256×256)
- `README.md` and `LICENSE`

Standalone `.rpm`/`.deb` files do not configure an auto-updating repository. On Fedora, prefer [COPR](#on-fedora-copr) for automatic updates via `dnf upgrade`.

### On Arch Linux (AUR)

```sh
yay -S tach
```

The AUR package builds for `x86_64` and `aarch64` from the tagged release tarball and installs the binary, man page, bash/zsh/fish/nushell completions, `tach.desktop`, hicolor SVG/PNG icons, `README.md`, and `LICENSE`.

### On Fedora (COPR)

```sh
sudo dnf copr enable kentobias/tach
sudo dnf install tach
```

COPR is Fedora's community build service, not an official Fedora repository. Builds are published for Fedora 44 and 45 on `x86_64` and `aarch64`, and update automatically with `sudo dnf upgrade`. The package requires `hicolor-icon-theme` and installs the binary, man page, bash/zsh/fish/nushell completions, `tach.desktop`, and icons.

### On macOS (Homebrew)

```sh
brew trust l1a/tach    # Homebrew 6.0+ only
brew tap l1a/tach
brew install tach
```

**Homebrew 6.0 and later require third-party taps to be trusted before their formulae will load.** Without `brew trust` first, `brew tap` fails with a misleading syntax error:

```text
Refusing to load formula l1a/tach/tach from untrusted tap l1a/tach.
Error: Cannot tap l1a/tach: invalid syntax in tap!
```

On Homebrew 5.x and earlier there is no `brew trust` command — skip that line and tap directly.

The formula builds from source (`rust` is installed as a build-time dependency) and also installs `man/tach.1` plus bash, zsh, and fish completions.

### On Windows (Scoop)

```powershell
scoop bucket add l1a https://github.com/l1a/scoop-tach
scoop install tach
```

The Scoop manifest supports both `x86_64` and `arm64` Windows builds from GitHub Releases.

### From source

To install a specific release tag along with its matching man page and shell completions (requires Rust, `just`, and Python 3):

```sh
git clone https://github.com/l1a/tach.git
cd tach
just install-tag "$(git describe --tags --abbrev=0)"
```

To install the current local checkout (including unreleased changes):

```sh
just install
```

On Unix-like systems, both recipes place `tach` in `~/.cargo/bin`, `tach.1` in `~/.local/share/man/man1`, and completions for bash, zsh, fish, elvish, nushell, and PowerShell in their per-user directories (respecting `XDG_DATA_HOME` / `XDG_CONFIG_HOME`). On Windows, run `just install-tag` from Git Bash.

Without `just`, `cargo install --path .` installs the binary only.

---

## Quick Start

```sh
tach
```

`tach` starts on the `Overview` tab using the `none` theme (inheriting your terminal's default background and foreground colors with ANSI accents) at a `1000 ms` sampling interval. No config file is required.

Common startup flags:

```sh
tach --theme tokyo-night --interval 500   # preset theme, 500 ms refresh
tach --theme none                         # inherit terminal default bg/fg
tach --tab processes                      # start on Processes (also: overview, cpu, gpu, io, sensors)
tach --stacked                            # stacked Net/Disk waves instead of mirrored dual-horizon
tach --include-fuse --include-loopback    # include fuse.* mounts and lo/lo0 interfaces
tach --json                               # emit one warmed JSON snapshot and exit
tach --jsonl --count 5                    # stream 5 NDJSON snapshots
tach --check-config                       # validate config.toml and exit non-zero on warnings/errors
tach --help                               # full flag reference
```

Aliases accepted by `--tab` (`-t`): `overview`, `cpu`, `gpu` (`npu`, `gpu-npu`), `io` (`net`, `disk`, `net-disk`, `disk-net`), `processes`, and `sensors`.

---

## Shell Completions

`tach --completions <SHELL>` writes completion scripts to stdout before loading any config file:

```sh
# Bash
tach --completions bash > ~/.local/share/bash-completion/completions/tach

# Zsh (ensure ~/.local/share/zsh/site-functions is on your $fpath)
tach --completions zsh > ~/.local/share/zsh/site-functions/_tach

# Fish
tach --completions fish > ~/.config/fish/completions/tach.fish
```

Also supported: `elvish`, `nushell`, and `power-shell` (alias `powershell`).

---

## Desktop Integration & Man Page

Linux `.rpm`, `.deb`, and AUR packages install a desktop entry (`assets/tach.desktop`, `Terminal=true`) alongside scalable SVG (`assets/tach.svg`) and 256×256 PNG (`assets/tach.png`) hicolor icons so `tach` appears in application launchers.

For the offline command reference:

```sh
man tach
```

---

## Next Steps

- [[Views and Controls]] — full guide to all 6 tabs, the Process Inspector, and keybindings
- [[Configuration and Theming]] — `config.toml` reference, includes, and custom/external themes
- [[Headless and JSON]] — scripting and monitoring pipelines with `--json` and `--jsonl`
- [[Troubleshooting]] — common Linux, macOS, and Windows questions
