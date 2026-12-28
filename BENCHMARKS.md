# Benchmarks & Verification (`blsd` vs `lsd 1.2.0` vs `/bin/ls`)

Measured on Apple M1 Max (macOS, APFS, Blood `0.0.25`) plus native Linux x86_64 verification (Fedora 45 / Ubuntu 24.04 container, Blood `0.0.26`).

- **`blsd` (macOS arm64):** `blood build blsd.main --opt z --lto full`, stripped, ad-hoc signed
- **`blsd` (Linux x86_64):** `blood build blsd.main --opt z --lto full`, stripped
- **`lsd`:** Homebrew `lsd 1.2.0` (Rust, arm64)
- **`/bin/ls`:** Apple native C `ls`

## Binary Size & Dynamic Libraries

| Binary | Size (bytes) | Size | Linked libraries |
| --- | ---: | ---: | --- |
| `blsd` (macOS arm64, `--opt z --lto full`) | 485,088 | 474 KiB | 1 (`libSystem.B.dylib` only) |
| `blsd` (Linux x86_64, `--opt z --lto full`) | 515,808 | 504 KiB | 1 (`libc.so.6` only) |
| `lsd 1.2.0` (macOS arm64) | 2,827,232 | 2,761 KiB | 5 (`libSystem`, `CoreFoundation`, `Security`, `libiconv`, `libz`) |
| `/bin/ls` (macOS universal) | 252,512 | 247 KiB | system |

`blsd` is **5.8× smaller** than `lsd 1.2.0` on macOS arm64.

## 14-Workload Speed & Peak Memory Suite (macOS arm64)

Each cell shows **median elapsed time** (1 warmup + 3–5 timed runs, including process startup) and **maximum resident set size (peak RSS)** from `/usr/bin/time -l`. TTY benchmarks ran inside a real 120×40 PTY with colors and Nerd Font icons enabled.

| Workload | `blsd` (Blood) | `lsd 1.2.0` (Rust) | `/bin/ls` (C) | `blsd` vs `lsd` |
| --- | ---: | ---: | ---: | ---: |
| 20 files `-la` (TTY, color+icons) | 5.34 ms / 2.12 MiB | 10.72 ms / 6.83 MiB | 4.63 ms / 1.52 MiB | **2.0× faster · 3.2× less RAM** |
| 5k files default grid (TTY) | 23.05 ms / 2.58 MiB | 259.75 ms / 10.41 MiB | 11.47 ms / 2.94 MiB | **11.3× faster · 4.0× less RAM** |
| 5k files `-la` (TTY, color+icons) | 56.09 ms / 3.00 MiB | 255.40 ms / 16.47 MiB | 49.92 ms / 3.50 MiB | **4.6× faster · 5.5× less RAM** |
| 50k files default (piped) | 58.08 ms / 4.44 MiB | 2,463.67 ms / 35.75 MiB | 91.92 ms / 7.78 MiB | **42.4× faster · 8.1× less RAM** |
| 50k files `-la` (piped) | 327.06 ms / 6.98 MiB | 2,524.31 ms / 66.61 MiB | 445.62 ms / 21.19 MiB | **7.7× faster · 9.5× less RAM** |
| 50k files `-f` (unsorted all) | 32.54 ms / 4.44 MiB | 2,494.88 ms / 38.44 MiB | 72.49 ms / 7.39 MiB | **76.7× faster · 8.7× less RAM** |
| 100k files `-la` (piped) | 746.56 ms / 12.12 MiB | 5,354.53 ms / 124.20 MiB | 877.86 ms / 40.77 MiB | **7.2× faster · 10.2× less RAM** |
| 20k broad tree `-laR` (500×40) | 150.83 ms / 2.34 MiB | 967.57 ms / 27.56 MiB | 158.06 ms / 1.80 MiB | **6.4× faster · 11.8× less RAM** |
| 20k broad tree `--tree` (500×40) | 28.75 ms / 2.02 MiB | 932.21 ms / 23.75 MiB | — | **32.4× faster · 11.8× less RAM** |
| 50-level deep tree `-laR` (2k files) | 22.08 ms / 2.30 MiB | 154.29 ms / 12.47 MiB | 23.34 ms / 1.52 MiB | **7.0× faster · 5.4× less RAM** |
| 50-level deep tree `--tree` (2k files) | 7.89 ms / 2.11 MiB | 133.90 ms / 10.14 MiB | — | **17.0× faster · 4.8× less RAM** |
| 2.5k Git repo `-la --git` | 25.79 ms / 1.55 MiB* | 24.42 ms / 3.91 MiB* | — | **~1.0× time · 2.5× lower footprint** |
| 2.5k Git repo `-laR --git` | 40.70 ms / 1.56 MiB* | 177.94 ms / 6.30 MiB* | — | **4.4× faster · 4.0× lower footprint** |
| 20k tree `\| head -1` (EPIPE) | 4.09 ms / 2.02 MiB (rc 141) | 1,025.24 ms / 23.78 MiB (rc 0) | 11.66 ms / 1.30 MiB | **251× faster · 11.8× less RAM** |

*\*Git rows show macOS peak memory footprint for the listing process (combined RSS including the spawned `git` child was 6.42–6.45 MiB for `blsd` vs 8.17–10.58 MiB for `lsd`).*

### Fixture Definitions

- **Flat fixtures (`20`, `5k`, `50k`, `100k`):** Empty files named `file-000000.txt` .. `file-099999.txt`.
- **Broad tree (`20k`):** 500 sibling directories (`dir-0000` .. `dir-0499`) with 40 `.rs` files each.
- **Deep tree (`50` levels):** 50 nested levels with 40 `.ts` files per level (2,000 files total).
- **Git repository (`2.5k`):** 25 directories × 100 tracked files plus 10 modified, 10 untracked, 10 ignored, and 1 staged file.

## Correctness & Platform Verification

- **macOS arm64 (Blood 0.0.25):** `blood check` ok · `blood lint` 0 findings · `blood test --release` 27/27 passed.
- **Linux x86_64 (Blood 0.0.26):** `blood check` ok · `blood lint` 0 findings · `blood test` 27/27 passed · native Fedora 45 execution verified (including `llistxattr` `@` detection).
- **Differential & adversarial suite (25/25 passed):**
  - PTY `-la` icon, color, mode, date, symlink, and quoting parity vs `lsd 1.2.0`
  - 100% `@` extended attribute parity vs macOS `/bin/ls -la@`
  - Cyclic `-L` symlinks (`-LR`, `-L --tree`, `-lL --total-size`), broken symlinks, `/dev/null` device major/minor, SI/IEC sizes (`1,000,000` → `1.0 MB`), comma byte separators, future ISO timestamps, control-character escape injection defense, `NO_COLOR`, `--json` schema validity, `--gitignore`, symlink own git status, hidden git column outside repos, `--grid -w`, `--max-shown`/`--tree-filter`, `-f`, `-H`, `-p`/`-F`/`--indicator-style`, malformed config stderr warnings, broken pipe exit `141`, and 240-byte filenames.

## Known Scope Boundaries

- YAML config parsing covers `lsd`'s settings, lists, and maps (not YAML anchors or block scalars).
- Dates use English weekday/month names and numeric timezone offsets.
- Native POSIX ACL `+` labels, SELinux context strings, and Windows attributes are not implemented.
- Cold filesystem cache and network volumes have not yet been separately benchmarked.
