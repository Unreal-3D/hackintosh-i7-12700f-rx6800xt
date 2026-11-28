# Geekbench 7 — CPU + GPU (macOS 26.7.3)

Environment:

- Geekbench 7.1.0 for macOS AVX2
- macOS 26.7.3 (Build 25G342)
- SMBIOS `MacPro7,1` (Acidanthera `Mac-27AD2F918AE68F61`)
- Intel Core i7-12700F, 12 cores / 20 threads (IntelHybridCores 0.3.0, mode 2)
- 96 GB DDR4-3200
- AMD Radeon RX 6800 XT 16 GB
- CPUFriend 1.3.0 + CPUFriendDataProvider (iMacPro1,1 frequency vectors)
- OpenCore 1.0.8

## Results

| Test | Score | Result |
|---|---:|---|
| CPU single-core | **2215** | https://browser.geekbench.com/v7/cpu/975580 |
| CPU multi-core | **13628** | https://browser.geekbench.com/v7/cpu/975580 |
| GPU Metal | **199635** | https://browser.geekbench.com/v7/gpu/444919 |

## CPU single-core workloads

| Workload | Score | Throughput |
|---|---:|---|
| File Compression | 2164 | 307.9 MB/sec |
| Navigation | 2763 | 15.2 routes/sec |
| HTML5 Browser | 1976 | 24.7 pages/sec |
| PDF Viewer | 2366 | 106.3 Mpixels/sec |
| Photo Library | 2154 | 7.38 images/sec |
| Clang | 2001 | 10.8 Klines/sec |
| Text Processing | 2040 | 120.4 pages/sec |
| Asset Compression | 2417 | 53.7 MB/sec |
| HDR | 1931 | 116.7 Mpixels/sec |
| Photo Editor | 1886 | 34.7 images/sec |
| Ray Tracer | 2234 | 627.6 Ksamples/sec |
| Structure from Motion | 2395 | 43.3 Kpixels/sec |
| Game Physics | 2284 | 92.4 FPS |
| Video Encoder | 2320 | 84.4 FPS |
| Audio Encoder | 2183 | 3.04 Msamples/sec |
| Video Player | 2505 | 264.8 FPS |

## CPU multi-core workloads

| Workload | Score | Throughput |
|---|---:|---|
| File Compression | 9134 | 1.27 GB/sec |
| Photo Library | 15573 | 53.4 images/sec |
| Clang | 19856 | 107.4 Klines/sec |
| Text Processing | 14517 | 856.5 pages/sec |
| Asset Compression | 25979 | 577.3 MB/sec |
| HDR | 6362 | 384.4 Mpixels/sec |
| Photo Editor | 5747 | 105.6 images/sec |
| Ray Tracer | 30557 | 8.58 Msamples/sec |

## GPU — Metal

Device: AMD Radeon RX 6800 XT

| Workload | Score | Throughput |
|---|---:|---|
| Background Blur | 144333 | 372.8 images/sec |
| Face Tracking | 300922 | 373.2 images/sec |
| Super Resolution | 364666 | 672.8 Kimages/sec |
| Horizon Detection | 196283 | 7.57 Gpixels/sec |
| Photo Filter | 181423 | 2.98 Kpixels/sec |
| Video Filter | 150084 | 40.7 Gpixels/sec |
| RAW | 258160 | 10.4 Gpixels/sec |
| Feature Matching | 240827 | 454.6 Mpixels/sec |
| Path Tracer | 140987 | 252.5 Mpixels/sec |
| Particle Physics | 141807 | 25423.3 FPS |
| Fluid Simulation | 190770 | 2811.0 FPS |

OpenCL was not run on macOS 26.
