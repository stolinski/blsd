# blsd

A fast, ultra-low-memory replacement for [`lsd`](https://github.com/lsd-rs/lsd) written in [Blood](https://blood-lang.org/).

Zero external package dependencies. Links only `libSystem` on macOS and `libc` on Linux. Includes adopted fixes and features from `lsd-rs/lsd`'s open PRs.

## Performance at a Glance

Measured on Apple M1 Max (macOS, APFS, median warm time + `/usr/bin/time -l` peak RSS) comparing `blsd` (`0.1.0`, Blood `0.0.25`, `--opt z --lto full`), Homebrew `lsd` (`1.2.0`), and Apple `/bin/ls`:

| Metric / Workload | `blsd` (Blood) | `lsd 1.2.0` (Rust) | `/bin/ls` (Apple C) | `blsd` vs `lsd` |
| --- | ---: | ---: | ---: | ---: |
| **Executable size (macOS arm64)** | **485 KB** (1 dylib) | 2,827 KB (5 dylibs) | 253 KB | **5.8× smaller** |
| **Executable size (Linux x86_64)** | **504 KB** (`libc` only) | — | — | verified on Blood 0.0.26 |
| **20 files `-la` (TTY, color+icons)** | **5.3 ms / 2.1 MiB** | 10.7 ms / 6.8 MiB | 4.6 ms / 1.5 MiB | **2.0× faster · 3.2× less RAM** |
| **5k files default grid (TTY)** | **23.1 ms / 2.6 MiB** | 259.8 ms / 10.4 MiB | 11.5 ms / 2.9 MiB | **11.3× faster · 4.0× less RAM** |
| **5k files `-la` (TTY, color+icons)** | **56.1 ms / 3.0 MiB** | 255.4 ms / 16.5 MiB | 49.9 ms / 3.5 MiB | **4.6× faster · 5.5× less RAM** |
| **50k files default (piped)** | **58.1 ms / 4.4 MiB** | 2,463.7 ms / 35.8 MiB | 91.9 ms / 7.8 MiB | **42.4× faster · 8.1× less RAM** |
| **50k files `-la` (piped)** | **327.1 ms / 7.0 MiB** | 2,524.3 ms / 66.6 MiB | 445.6 ms / 21.2 MiB | **7.7× faster · 9.5× less RAM** |
| **50k files `-f` (unsorted all)** | **32.5 ms / 4.4 MiB** | 2,494.9 ms / 38.4 MiB | 72.5 ms / 7.4 MiB | **76.7× faster · 8.7× less RAM** |
| **100k files `-la` (piped)** | **746.6 ms / 12.1 MiB** | 5,354.5 ms / 124.2 MiB | 877.9 ms / 40.8 MiB | **7.2× faster · 10.2× less RAM** |
| **20k broad tree `-laR`** | **150.8 ms / 2.3 MiB** | 967.6 ms / 27.6 MiB | 158.1 ms / 1.8 MiB | **6.4× faster · 11.8× less RAM** |
| **20k broad tree `--tree`** | **28.8 ms / 2.0 MiB** | 932.2 ms / 23.8 MiB | — | **32.4× faster · 11.8× less RAM** |
| **50-level deep tree `--tree`** | **7.9 ms / 2.1 MiB** | 133.9 ms / 10.1 MiB | — | **17.0× faster · 4.8× less RAM** |
| **2.5k-file Git repo `-laR --git`** | **40.7 ms / 1.6 MiB*** | 177.9 ms / 6.3 MiB* | — | **4.4× faster · 4.0× lower footprint** |
| **20k `--tree \| head -1` (EPIPE)** | **4.1 ms / 2.0 MiB** | 1,025.2 ms / 23.8 MiB | 11.7 ms / 1.3 MiB | **251× faster · 11.8× less RAM** |

*\*Peak memory footprint on macOS. On 50k–100k listings, `blsd` is also faster and uses up to 3.4× less RAM than Apple's `/bin/ls`.*

Full methodology, all 14 workloads, and parity checks live in [BENCHMARKS.md](BENCHMARKS.md).

## Why `lsd` Uses So Much RAM — and How `blsd` Fixes It

Profiling `lsd 1.2.0` and auditing its codebase exposed six compounding bottlenecks:

1. **Whole-tree retention in memory:** `lsd`'s `Meta` struct is 344 bytes inline plus 4 heap allocations (~504–568 bytes/entry), and `-R`/`--tree` hold the entire recursive `Vec<Meta>` tree in RAM simultaneously. `blsd` uses compact flat/columnar batches and streams directory-by-directory on an explicit stack, keeping 20k-file trees at ~2.0–2.3 MiB RSS.
2. **Double-buffered output & ignored broken pipes:** `lsd` concatenates all rendered output into one giant `String` and `print_output!` copies it a second time via `format!` before writing—so `lsd --tree | head -1` scans the entire tree first. `blsd` streams directly through a 64 KiB `StdoutWriter` and exits `141` immediately on `BrokenPipe`.
3. **Unconditional syscall storm:** `lsd` makes 3 failing Linux `getxattr` syscalls per file on macOS (150k wasted syscalls on 50k files), a duplicate `lstat` inside `lscolors`, and 7 syscalls per symlink. `blsd` gates every syscall by active columns (`NeedMask`), uses dirfd-relative `fstatat`/`readlinkat`, skips xattrs outside `-l`, and runs a single lazy `listxattr`/`llistxattr` only when permissions are displayed.
4. **Sort and formatting allocation churn:** `lsd`'s `Name::cmp` allocates two lowercased `String`s on every comparison (`O(N log N)` allocations), builds per-char permission strings, and runs `O(N²)` grid layout search. `blsd` sorts compact indices with zero-allocation ASCII folding and deterministic raw-byte tiebreaks, and packs grids with a bounded single-pass calculation.
5. **Startup overhead on every run:** `lsd` builds and throws away two 616-row icon `HashMap`s inside `Colors::new(Default)` (1,310 allocs) and parses a 4 KB embedded default YAML config whenever no `config.yaml` exists. `blsd` compiles Nerd Font/Unicode icons and default themes as static tables and only parses YAML when a user config file exists.
6. **Dependency & binary bloat:** `lsd` pulls in 240 Cargo packages (including `libgit2`, ICU via `url`, both `chrono` and `jiff`, `crossterm`, `clap`, `serde_yaml`) for a 2.83 MB binary linked against 5 dylibs. `blsd` has zero external dependencies (`deps: []`), uses lazy pathspec-scoped `git status --porcelain=v2 -z` only when `--git` is active, and strips to 485 KB (macOS) / 504 KB (Linux).

> **macOS note:** macOS also runs an unrelated built-in system daemon named `lsd` (`/usr/libexec/lsd`, Apple's Launch Services Daemon) that stays resident in Activity Monitor. `blsd` replaces the Rust CLI `ls` alternative, not Apple's system daemon.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the complete technical deep dive and 52-PR triage.

## Highlights Adopted from `lsd`'s Open PRs

`blsd` incorporates the strongest fixes and features from an audit of all 52 open PRs on `lsd-rs/lsd`:

- **Performance & syscalls:** Column-gated lazy syscalls (#1272), macOS/Linux `@` extended attribute indicator in `-l` only (#962, with `--no-xattr` opt-out), immediate `EPIPE` exit `141` (#668).
- **Safety & quoting:** Control-character escaping even with `--literal` (#1205), GNU `ls`-compatible shell quoting (#1269), visited `(dev, ino)` cycle guard for `-L` dereferencing (#648, #1274).
- **Formatting & display:** True 1000-base `--size si` alongside `iec` (#826), `--size-separator en` (#1146), device major/minor numbers (#1280), right-aligned hard links (#1271), ISO dates with future-year guard and dual-line `--date` (#1276, #1189, #1227), `--grid` + `-w/--width` (#1278, #1238, #1215), TTY-aware `--header` underline (#777), clean ANSI-free `--json` (#1099).
- **Sorting & filtering:** Deterministic raw-name tiebreaks (#1267), case-sensitive `--sort Name`/`Extension` (#1281), `--ftime atime|mtime|ctime|btime` (#1110), GNU `-f` (`-a -U`) (#1232), `-H` command-line symlink dereference (#1255), `--indicator-style` / `-p` / `--file-type` / `-F` (#863), `--gitignore` native matcher without full repo status scans (#1071), `--ignore-glob` applying to `.`/`..` (#848), `--max-shown` and `--tree-filter` (#1203).
- **Git, themes & icons:** Hide git column outside repos (#1270), symlink's own git status (#1273), `--sort git` in config (#1275), `NO_COLOR` precedence (#1240), `ls_colors` and dark/light dual themes in config (#1265, #1219), stderr theme/config warnings (#947), directory-with-extension icon fix (#973), prefix icon matching (#1228), Unicode width/alignment fixes (#1277, #1266).

## Install

### Pre-built Binaries

Download from [GitHub Releases](https://github.com/stolinski/blsd/releases/latest):

```sh
# macOS (Apple Silicon)
mkdir -p ~/.local/bin
curl -fsSL https://github.com/stolinski/blsd/releases/latest/download/blsd-darwin-arm64 -o ~/.local/bin/blsd
chmod +x ~/.local/bin/blsd

# Linux (x86_64)
mkdir -p ~/.local/bin
curl -fsSL https://github.com/stolinski/blsd/releases/latest/download/blsd-linux-x86_64 -o ~/.local/bin/blsd
chmod +x ~/.local/bin/blsd
```

Then alias `ls` in your shell config (`~/.zshrc` or `~/.bashrc`):

```sh
alias ls='blsd -la'
```

### Build from Source

Requires [Blood](https://blood-lang.org/) (`0.0.25` or `0.0.26`):

```sh
blood check && blood lint && blood test --release
mkdir -p target
blood build blsd.main --opt z --lto full -o target/blsd
strip target/blsd

# macOS ad-hoc signing
codesign --force -s - target/blsd
```

## Usage Examples

```sh
blsd -la                              # Long listing with hidden files, icons, colors, and @ xattrs
blsd --tree --depth 3 --gitignore     # Streaming tree respecting .gitignore
blsd -lg --sort git                   # Long listing with lazy git status column
blsd --grid -w 100 --blocks name,size # Multi-block grid at fixed width (works when piped)
blsd --size si --size-separator en -l # True 1000-base SI units or comma-grouped byte sizes
blsd --json                           # Structured ANSI-free JSON output
blsd --generate-config                # Print a starter config.yaml
blsd --help
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
Static Nerd Font and Unicode icon mappings are derived from [`lsd-rs/lsd`](https://github.com/lsd-rs/lsd) (commit `84aee40`), also under Apache 2.0 ([LICENSE-lsd](LICENSE-lsd)).
