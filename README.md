# lgrep — Ultra-fast parallel grep in LisaacΩ

**lgrep** is a minimal, high-speed text search CLI tool (inspired by `ripgrep`) written in **LisaacΩ** using its **COP (Concurrent Object-Oriented Programming)** actor model (`-cop`).

Zero manual locks, zero mutexes, compiled to native C + machine code.

---

## Benchmark Results

Measured on Windows (PowerShell `Measure-Command`) searching `"String_buffer"` across the entire `Lisaac/` repository (with full `file:line:content` output):

| Tool | Mode | Time | Speedup vs `findstr` |
| :--- | :--- | :---: | :---: |
| **`findstr /s /n`** | Windows native | 1006.1 ms | 1.0x |
| **`lgrep`** (initial) | Single-thread | 1332.6 ms | 0.75x |
| **`lgrep`** (+ 512B binary pre-check & `fwrite`) | Single-thread | 352.3 ms | **2.7x** |
| **`lgrep -cop`** (8 active workers) | **Multi-thread (`-cop`)** | **176.4 ms** | **5.7x** |

---

## How It Works

1. **Boyer-Moore-Horspool**: Fast byte-level substring search skipping mismatched characters.
2. **512-byte Binary Pre-check**: Reads only the first 512 bytes of each file to skip binaries before allocating or reading the rest of the file.
3. **Lock-free Concurrency (`-cop`)**:
   - `Lgrep` walks the directory tree and dispatches file paths round-robin to 8 `Search_worker` active objects.
   - Each `Search_worker` has its own thread, FIFO queue, read buffer, and output buffer — **no shared mutable state, no locks**.
   - `Match_printer` serializes buffered output blocks (`fwrite` + 64 KB `stdout` buffer) cleanly.

---

## Build & Run

From the `Lisaac/` directory:

```powershell
# Compile with COP concurrency and full optimizations (-boost)
.\bin\lisaac.exe projects\lgrep\lgrep.li -cop -boost -q

# Run
.\projects\lgrep\lgrep.exe "String_buffer" .
```

### Reproduce the Benchmark

```powershell
$t1 = Measure-Command { .\projects\lgrep\lgrep.exe "String_buffer" . | Out-Null }
$t2 = Measure-Command { findstr /s /n "String_buffer" * | Out-Null }
Write-Output "lgrep -cop: $($t1.TotalMilliseconds) ms"
Write-Output "findstr:    $($t2.TotalMilliseconds) ms"
```
