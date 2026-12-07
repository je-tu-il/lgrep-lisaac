# lgrep — Ultra-fast parallel grep in LisaacΩ

**lgrep** is a minimal, high-speed text search CLI tool (inspired by `ripgrep`) written in **LisaacΩ** using its **COP (Concurrent Object-Oriented Programming)** actor model (`-cop`), Win32 direct I/O, and SIMD `memchr` scanning.

---

## Visual Performance Comparison (Full `Lisaac/` Repository Search)

```text
Execution Time (ms) — Lower is better
──────────────────────────────────────────────────────────────────────
lgrep -cop (8 workers + AVX2) ██████                                  229.2 ms  [5.5x faster!]
lgrep (single-thread opt)     █████████                               352.3 ms  [3.6x faster]
findstr /s /n (Windows)       ████████████████████████████████████  1,272.1 ms
```

| Tool | Mode | Time | Speedup vs `findstr` |
| :--- | :--- | :---: | :---: |
| **`findstr /s /n`** | Windows native | 1,272.1 ms | 1.0x |
| **`lgrep`** (+ 512B binary pre-check & `fwrite`) | Single-thread | 352.3 ms | 3.6x |
| **`lgrep -cop`** (8 active workers + Win32 + SIMD) | **Multi-thread (`-cop`)** | **229.2 ms** | **5.5x** |

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lgrep\lgrep.li -cop -hyper_boost -cc_option "-march=native" -q
.\projects\lgrep\lgrep.exe "String_buffer" .
```
