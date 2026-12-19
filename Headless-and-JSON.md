# Headless and JSON

`tach` supports non-interactive JSON output without entering raw terminal mode, making it straightforward to capture snapshots, feed status bars, log time series, or inspect telemetry with `jq`.

---

## Modes

### Single snapshot (`--json`)

```sh
tach --json
```

Warms live counter baselines with an initial sample, waits up to `min(interval_ms, 350 ms)` for the delta sample, emits one JSON line containing `hardware` and `snapshot` keys to stdout, and exits. Conflicts with `--jsonl`.

### Streaming NDJSON (`--jsonl`)

```sh
tach --jsonl                    # stream indefinitely at interval_ms
tach --jsonl --count 5          # emit exactly 5 snapshots and exit
tach --jsonl -i 500 --count 10  # stream 10 snapshots every 500 ms
```

Each line is a self-contained JSON object (`{"hardware": ..., "snapshot": ...}`). The first frame uses the same capped warmup delay (`min(interval_ms, 350 ms)`) so the stream starts quickly even with a large `-i` interval; subsequent frames use the configured `interval_ms`.

Useful flags in headless mode:

- `-i`, `--interval <MS>` — delay between samples (`200..=10000`, default `1000`)
- `--include-fuse` — include `fuse.*` filesystems in disk usage telemetry
- `--include-loopback` — include loopback (`lo` / `lo0`) interfaces in network telemetry
- `--config <PATH>` — load settings from an alternate TOML config file

---

## `jq` examples

Inspect the top-level keys:

```sh
tach --json | jq 'keys'
# ["hardware", "snapshot"]
```

Read CPU and memory overview:

```sh
tach --json | jq '{cpu: .snapshot.cpu, mem: .snapshot.memory}'
```

Inspect GPUs and active GPU processes:

```sh
tach --json | jq '.snapshot.gpus'
```

Inspect Linux Pressure Stall Information (when present):

```sh
tach --json | jq '.snapshot.pressure'
```

Stream compact CPU totals over 5 ticks:

```sh
tach --jsonl --count 5 -i 500 | jq -c '{total_cpu_pct: .snapshot.cpu.total_pct}'
```

---

## Pipeline hygiene

- **Clean `BrokenPipe` (`EPIPE`) exit**: headless `--json` / `--jsonl` (and `--completions`) write through checked stdout writers, so downstream tools closing early (for example, `tach --jsonl | head -n 1`) exit cleanly with status 0 instead of panicking.
- **Prompt Unix FIFO shutdown**: on Unix systems, `--jsonl` polls stdout for `POLLHUP | POLLERR` in 50 ms slices while sleeping between frames so closed downstream readers stop the stream immediately (avoiding `POLLNVAL`, which macOS reports for `/dev/null`).

---

## Privacy guarantee

Process environment variables are **never** polled automatically and are **never** included in `--json` or `--jsonl` output. They are only fetched on demand inside the interactive Process Inspector when you explicitly press `e`, and sensitive values are masked by default.
