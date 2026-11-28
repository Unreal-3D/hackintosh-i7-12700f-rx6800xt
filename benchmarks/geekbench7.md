# Geekbench 7 — CPU (macOS 26.7.3)

Environment:

- Geekbench 7.1.0 for macOS AVX2
- macOS 26.7.3 (Build 25G342)
- SMBIOS `MacPro7,1` (Acidanthera `Mac-27AD2F918AE68F61`)
- Intel Core i7-12700F, 8 cores / 20 threads (pre-IHC), 96 GB DDR4-3200
- CPUFriend 1.3.0 + CPUFriendDataProvider (iMacPro1,1 frequency vectors)
- **Before IntelHybridCores was enabled**

Result: https://browser.geekbench.com/v7/cpu/968755 (uploaded 2026-11-26)

| Metric | Score |
|---|---|
| Single-Core | **2234** |
| Multi-Core | **14233** |

With the current EFI (IntelHybridCores 0.3.0, mode 2), Geekbench 7 drops to about
**1938 single-core / 13411 multi-core** because some benchmark workers are classified as
background and scheduled on E-cores. These pre-IHC scores are kept as the CPU-frequency
reference; the machine is tuned for UE5/UBT build throughput, not Geekbench.

## Single-core workloads

| Workload | Score | Throughput |
|---|---|---|
| File Compression | 2141 | 304.6 MB/sec |
| Navigation | 2742 | 15.1 routes/sec |
| HTML5 Browser | 1948 | 24.4 pages/sec |
| PDF Viewer | 2361 | 106.0 Mpixels/sec |
| Photo Library | 2182 | 7.48 images/sec |
| Clang | 1994 | 10.8 Klines/sec |
| Text Processing | 2078 | 122.6 pages/sec |
| Asset Compression | 2420 | 53.8 MB/sec |
| HDR | 1919 | 115.9 Mpixels/sec |
| Photo Editor | 1890 | 34.7 images/sec |
| Ray Tracer | 2234 | 627.5 Ksamples/sec |
| Structure from Motion | 2872 | 51.9 Kpixels/sec |
| Game Physics | 2219 | 89.7 FPS |
| Video Encoder | 2314 | 84.2 FPS |
| Audio Encoder | 2187 | 3.04 Msamples/sec |
| Video Player | 2488 | 263.0 FPS |

## Multi-core workloads

| Workload | Score | Throughput |
|---|---|---|
| File Compression | 9550 | 1.33 GB/sec |
| Photo Library | 17098 | 58.6 images/sec |
| Clang | 20273 | 109.6 Klines/sec |
| Text Processing | 15256 | 900.1 pages/sec |
| Asset Compression | 25844 | 574.2 MB/sec |
| HDR | 7479 | 451.9 Mpixels/sec |
| Photo Editor | 5665 | 104.1 images/sec |
| Ray Tracer | 30454 | 8.55 Msamples/sec |

## Comparison

| System | Single-Core | Multi-Core |
|---|---|---|
| macOS 26.7.3, MacPro7,1, CPUFriend | **2234** | **14233** |
| macOS 15.8.3, iMacPro1,1 | 2207 | 12703 |
| macOS 15.8.1, iMacPro1,1 | 2219 | 13134 |

Tahoe with the CPUFriend fix matches or slightly exceeds the macOS 15 CPU results
(single-core +0.7%, multi-core +8.4% vs 15.8.1). The 15.8.3 result is
https://browser.geekbench.com/v7/cpu/926063; the 15.8.1 result is
https://browser.geekbench.com/v7/cpu/701753.

## GPU

GPU benchmarks were not re-run on macOS 26. The macOS 15.8.1 results on the `macos15`
branch are: Metal **202470**, OpenCL **110274** (same RX 6800 XT).
