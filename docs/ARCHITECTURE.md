# Architecture & Root-Cause Analysis

`blsd` was designed from a systematic audit of `lsd-rs/lsd` (`v1.2.0` / `84aee40`) and all 52 of its open pull requests as of December 2026.

## 1. Root Causes of `lsd`'s RAM, CPU, and Binary Overhead

| Bottleneck | Where in `lsd-rs/lsd` | Measured Impact | How `blsd` Eliminates It |
| --- | --- | --- | --- |
| **344 B `Meta` + 4 heap allocs/entry** | `src/meta/mod.rs:45-61` | ~504–568 B/entry; 66.6 MiB on 50k `-la`, 124.2 MiB on 100k `-la` | Compact `Entry` + shared name arena + `NeedMask`-gated dense metadata columns |
| **Whole-tree retention** | `src/core.rs`, `Option<Vec<Meta>>` | 27.6 MiB on 20k `-laR` (vs `/bin/ls` 1.8 MiB) | Explicit iterative directory stack; each `Batch` is sorted, streamed, and dropped before advancing |
| **Double-buffered output** | `src/display.rs` + `print_output!` `format!` (`src/main.rs:102`) | 2× full rendered output in RAM; `\| head -1` takes 1,025 ms | Single 64 KiB `std.io.StdoutWriter`; immediate exit `141` on `IoKind.BrokenPipe` |
| **Syscall storm** | `access_control.rs:19-31`, `lscolors`, `symlink.rs` | 3 failing Linux `getxattr` calls/file on macOS; 7 syscalls/symlink; 2.45 s kernel time on 50k `-la` | Dirfd-relative `DirFd`/`fstatat_in`/`readlinkat`; zero xattr calls outside `-l`; single lazy `listxattr`/`llistxattr` in `-l` |
| **Allocating sort & grid** | `src/meta/name.rs:200-204`, `term_grid` | 2 `String` allocs per comparison (`O(N log N)`), `O(N²)` grid fit | Index-based sort with zero-alloc ASCII folding + deterministic byte tiebreak; bounded grid calculation |
| **Startup waste** | `Colors::new(Default)` (`Theme::default()`), `DEFAULT_CONFIG` YAML | 1,310 discarded icon `HashMap` allocs + 4 KB YAML parse every run | Static compile-time icon & color tables; zero YAML parsing unless a user config file exists |
| **Dependency bloat** | `Cargo.lock` (240 crates), `git2`/`libgit2` | 2.83 MB binary linking 5 dylibs; linear-scan `Vec` in `GitCache` | Zero external Blood deps (`deps: []`); lazy pathspec-scoped `git status --porcelain=v2 -z`; 485 KB binary |

## 2. Module Layout (`src/`)

- `src/main.blood` — Entrypoint, CLI/config dispatch, exit-code contract (`0`, `1`, `2`, `141` on `BrokenPipe`).
- `src/cli.blood` — Zero-dependency hand-rolled CLI parser with `lsd` flag precedence, `--generate-config`, `--help`, `--version`.
- `src/config.blood` — XDG/macOS config & theme discovery (`~/.config/lsd`, `~/Library/Application Support/lsd`, `$XDG_CONFIG_HOME/lsd`), lightweight YAML subset reader, stderr warnings.
- `src/entry.blood` — Compact `Batch`, name arena, optional dense metadata columns, `NeedMask` capability bitset.
- `src/scan.blood` — Dirfd-relative scanning (`DirFd`, `fstatat_in`, `readlinkat`), early hidden/glob/`.gitignore` filtering, lazy symlink & xattr resolution.
- `src/walk.blood` — Explicit-stack streaming traversal for flat, `-R`, and `--tree` modes, visited `(dev, ino)` cycle guard for `-L`, `--total-size`, `--max-shown`, `--tree-filter`.
- `src/sort.blood` — Zero-alloc index sorting (case-insensitive, case-sensitive `Name`/`Extension`, version/natural sort, time `--ftime`, size, git, `-U`/`-f`, dir grouping, deterministic tiebreaks).
- `src/render.blood` & `src/grid.blood` — 64 KiB streaming writer, column-width pre-pass, bounded column-major grid layout, `--header`, `--json`.
- `src/format.blood` & `src/escape.blood` — Zero-alloc formatting for permissions, SI/IEC/comma sizes, device major/minor, ISO/relative/custom/dual-line dates, control-character escaping, GNU shell quoting, OSC 8 hyperlinks.
- `src/icons.blood` & `src/style.blood` — Static Nerd Font & Unicode icon tables (exact name, prefix, extension, dir-safe precedence), default dark/light themes, `LS_COLORS` parser, `NO_COLOR`.
- `src/git.blood` & `src/glob.blood` — Lazy pathspec-scoped `git status --porcelain=v2 -z` integration + native `.gitignore` and glob matchers.
- `src/sys.blood` — Minimal 4-symbol libc FFI (`getpwuid`, `getgrgid`, `listxattr`, `llistxattr`) with cached owner/group name maps.

## 3. Open PR Triage Summary (52 PRs Reviewed)

All 52 open PRs on `lsd-rs/lsd` were audited (`23 ADOPT · 21 ADAPT · 8 SKIP`):

- **Adopted / Adapted (44 PRs):** `#777`, `#826` (fixed 1000-base rollover), `#848`, `#862`, `#863`, `#947`, `#962`, `#973` (fixed executable/extension order), `#1071` (native `.gitignore` without `GitCache`), `#1099` (ANSI-free JSON), `#1110`, `#1122`, `#1146`, `#1189`, `#1202`, `#1203`, `#1205`, `#1215`, `#1219`, `#1226`, `#1227`, `#1228`, `#1232`, `#1238`, `#1240`, `#1248`, `#1255`, `#1263`, `#1265`, `#1266`, `#1267`, `#1268`, `#1269`, `#1270`, `#1271`, `#1272`, `#1273`, `#1274`, `#1275`, `#1276`, `#1277`, `#1278`, `#1280`, `#1281`.
- **Skipped (8 PRs):** `#569` (superseded by `#1146`), `#1103` (superseded by `#863`), `#1180` (reads file contents on every run), `#1209` (Rust `xdg` crate bump), `#1212` (global `setlocale` + per-comparison `strcoll`), `#1245`, `#1247`, `#1282` (upstream README/CI housekeeping).
