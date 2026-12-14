# Orin benchmark history

Written by `.github/workflows/bench.yml` (nightly and manual runs on `main`); one JSON file per run in [`history/`](history/), charts rendered by `tooling/benchmarks` (`bench-report render`, no external services). The same data as a stand-alone page: [`report.html`](report.html). Metrics and methodology: `docs/benchmarks.md` on `main`. Do not edit this branch by hand.

59 runs, 2026-10-14 to 2026-12-14. Latest: [`7635a6de4b`](https://github.com/HenrySchwerdt/orin/commit/7635a6de4ba00d5f68f1c6355860428eaad22201).

Instruction counts are the regression metric: they are deterministic for single-threaded programs, while wall time on a shared runner moves by 10-25 % between identical binaries.

![Orin to C wall-time ratio per benchmark over time](charts/ratio_wall.svg)

![Orin to C executed-instruction ratio per benchmark over time](charts/ratio_instructions.svg)

![Self-compile instructions and wall time over time](charts/selfcompile.svg)

![Parallel speedup by worker threads](charts/parallel.svg)

## Latest run


Commit `7635a6de4b` (main), 2026-12-14T20:39:35Z. Machine: AMD EPYC 9V74 80-Core Processor, 4 cores, 15.6 GiB, Linux-7.0.0-1020-azure-x86_64-with-glibc2.43. Runs per cell: 5 (median after one warm-up).

<details><summary>Tool versions</summary>

- cc: `cc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`
- clang: `Ubuntu clang version 21.1.8 (6ubuntu1)`
- go: `go version go1.24.13 linux/amd64`
- java: `openjdk version "21.0.13.1" 2026-11-17 LTS`
- python: `3.14.4`
- rustc: `rustc 1.100.1 (20ddd0171 2026-11-25)`
- valgrind: `valgrind-3.26.0`

</details>

### Wall time, seconds (median; min-max)

| benchmark | Orin (C backend) | Orin (LLVM backend) | C | Go | Java | Rust |
|---|---:|---:|---:|---:|---:|---:|
| appends | 0.010 (0.010-0.010) | 0.008 (0.008-0.008) | 0.005 (0.005-0.005) | 0.017 (0.014-0.017) | 0.069 (0.066-0.076) | 0.004 (0.004-0.005) |
| bintrees | 0.429 (0.427-0.432) | 0.415 (0.411-0.441) | 1.047 (1.044-1.055) | 1.258 (1.249-1.280) | 0.348 (0.345-0.357) | 1.252 (1.248-1.257) |
| bytesstr | 0.042 (0.041-0.042) | 0.036 (0.036-0.037) | 0.023 (0.023-0.024) | 0.012 (0.009-0.014) | 0.101 (0.097-0.109) | 0.043 (0.040-0.044) |
| fib | 0.278 (0.278-0.278) | 0.351 (0.351-0.351) | 0.172 (0.172-0.173) | 0.664 (0.661-0.666) | 0.408 (0.402-0.410) | 0.350 (0.349-0.350) |
| html | 0.158 (0.157-0.159) | 0.128 (0.126-0.130) | 0.143 (0.143-0.146) | 0.244 (0.230-0.251) | n/a | n/a |
| html_hand | 0.130 (0.129-0.132) | 0.097 (0.092-0.099) | n/a | n/a | n/a | n/a |
| http_parse | 0.120 (0.119-0.121) | 0.104 (0.104-0.104) | n/a | n/a | n/a | n/a |
| mapfreq | 0.171 (0.168-0.174) | 0.169 (0.167-0.171) | 0.078 (0.075-0.079) | 0.115 (0.115-0.118) | n/a | n/a |
| mutres | 0.185 (0.185-0.186) | 0.150 (0.150-0.151) | 0.041 (0.041-0.041) | 0.047 (0.046-0.047) | 0.091 (0.089-0.092) | 0.043 (0.041-0.043) |
| nbody | 0.070 (0.070-0.070) | 0.084 (0.084-0.084) | 0.083 (0.082-0.083) | 0.094 (0.093-0.094) | n/a | n/a |
| pqueue | 0.163 (0.161-0.164) | 0.134 (0.133-0.138) | 0.079 (0.078-0.081) | 0.212 (0.211-0.217) | 0.266 (0.259-0.276) | 0.100 (0.099-0.104) |
| qsort_func | 0.228 (0.227-0.228) | 0.235 (0.233-0.236) | 0.208 (0.207-0.210) | 0.427 (0.422-0.448) | n/a | n/a |
| qsort_inplace | 0.129 (0.125-0.131) | 0.137 (0.134-0.139) | 0.096 (0.096-0.097) | 0.137 (0.129-0.144) | n/a | n/a |
| sieve | 0.128 (0.126-0.132) | 0.129 (0.129-0.133) | 0.120 (0.116-0.124) | 0.492 (0.446-0.527) | 0.178 (0.173-0.185) | 0.117 (0.114-0.134) |
| sortedmap | 0.266 (0.263-0.271) | 0.277 (0.276-0.279) | n/a | n/a | n/a | n/a |
| streams | 0.127 (0.127-0.128) | 0.124 (0.124-0.125) | n/a | n/a | n/a | n/a |
| strings | 0.082 (0.081-0.082) | 0.081 (0.081-0.081) | 0.071 (0.070-0.072) | 0.076 (0.071-0.086) | 0.238 (0.237-0.254) | 0.032 (0.032-0.033) |
| tasks | 4.330 (4.286-4.367) | 4.174 (4.148-4.238) | n/a | n/a | n/a | n/a |
| url | 0.379 (0.373-0.381) | 0.332 (0.330-0.344) | n/a | n/a | n/a | n/a |
| wordfreq | 0.131 (0.130-0.139) | 0.126 (0.125-0.126) | 0.107 (0.106-0.119) | 0.121 (0.120-0.122) | n/a | n/a |

### Ratio to C (wall-time median; lower is better, 1.00x = as fast as C)

| benchmark | Orin C/C | Orin LLVM/C | Go/C | Java/C | Rust/C |
|---|---:|---:|---:|---:|---:|
| appends | 1.84x | 1.48x | 3.16x | 13.08x | 0.84x |
| bintrees | 0.41x | 0.40x | 1.20x | 0.33x | 1.20x |
| bytesstr | 1.78x | 1.56x | 0.52x | 4.30x | 1.83x |
| fib | 1.62x | 2.04x | 3.86x | 2.37x | 2.03x |
| html | 1.11x | 0.89x | 1.71x | n/a | n/a |
| html_hand | n/a | n/a | n/a | n/a | n/a |
| http_parse | n/a | n/a | n/a | n/a | n/a |
| mapfreq | 2.19x | 2.16x | 1.48x | n/a | n/a |
| mutres | 4.53x | 3.66x | 1.14x | 2.22x | 1.04x |
| nbody | 0.85x | 1.02x | 1.13x | n/a | n/a |
| pqueue | 2.06x | 1.69x | 2.69x | 3.37x | 1.27x |
| qsort_func | 1.09x | 1.13x | 2.05x | n/a | n/a |
| qsort_inplace | 1.34x | 1.42x | 1.42x | n/a | n/a |
| sieve | 1.06x | 1.08x | 4.10x | 1.48x | 0.97x |
| sortedmap | n/a | n/a | n/a | n/a | n/a |
| streams | n/a | n/a | n/a | n/a | n/a |
| strings | 1.15x | 1.14x | 1.08x | 3.37x | 0.46x |
| tasks | n/a | n/a | n/a | n/a | n/a |
| url | n/a | n/a | n/a | n/a | n/a |
| wordfreq | 1.22x | 1.17x | 1.13x | n/a | n/a |

### CPU time (user + sys, median s) and peak RSS (MiB)

| benchmark | orin CPU | llvm CPU | c CPU | go CPU | java CPU | rust CPU | orin RSS | llvm RSS | c RSS | go RSS | java RSS | rust RSS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| appends | 0.009 | 0.008 | 0.005 | 0.024 | 0.108 | 0.004 | 4.8 | 5.0 | 4.8 | 9.8 | 48.0 | 5.2 |
| bintrees | 0.428 | 0.415 | 1.047 | 2.685 | 0.402 | 1.252 | 17.7 | 17.8 | 9.6 | 12.0 | 301.1 | 10.1 |
| bytesstr | 0.041 | 0.036 | 0.023 | 0.019 | 0.120 | 0.042 | 11.6 | 11.8 | 11.6 | 7.2 | 103.3 | 5.0 |
| fib | 0.278 | 0.351 | 0.172 | 0.667 | 0.420 | 0.350 | 1.6 | 1.9 | 1.5 | 1.7 | 38.7 | 2.1 |
| html | 0.158 | 0.127 | 0.143 | 0.331 | n/a | n/a | 4.0 | 4.1 | 2.1 | 7.7 | n/a | n/a |
| html_hand | 0.129 | 0.097 | n/a | n/a | n/a | n/a | 2.7 | 2.8 | n/a | n/a | n/a | n/a |
| http_parse | 0.119 | 0.103 | n/a | n/a | n/a | n/a | 1.8 | 2.0 | n/a | n/a | n/a | n/a |
| mapfreq | 0.171 | 0.168 | 0.078 | 0.129 | n/a | n/a | 11.2 | 11.5 | 5.0 | 7.3 | n/a | n/a |
| mutres | 0.185 | 0.150 | 0.041 | 0.047 | 0.121 | 0.042 | 1.7 | 1.8 | 1.5 | 1.8 | 39.1 | 2.1 |
| nbody | 0.070 | 0.084 | 0.082 | 0.094 | n/a | n/a | 1.9 | 1.9 | 1.9 | 1.8 | n/a | n/a |
| pqueue | 0.162 | 0.133 | 0.079 | 0.228 | 0.336 | 0.100 | 6.3 | 6.5 | 4.8 | 14.4 | 62.2 | 5.2 |
| qsort_func | 0.227 | 0.234 | 0.208 | 0.549 | n/a | n/a | 36.4 | 36.6 | 22.0 | 41.2 | n/a | n/a |
| qsort_inplace | 0.128 | 0.136 | 0.096 | 0.174 | n/a | n/a | 16.9 | 17.1 | 16.8 | 28.6 | n/a | n/a |
| sieve | 0.127 | 0.129 | 0.120 | 0.838 | 0.204 | 0.116 | 77.9 | 78.2 | 77.7 | 304.0 | 116.1 | 78.4 |
| sortedmap | 0.266 | 0.276 | n/a | n/a | n/a | n/a | 11.3 | 11.5 | n/a | n/a | n/a | n/a |
| streams | 0.127 | 0.124 | n/a | n/a | n/a | n/a | 39.9 | 40.1 | n/a | n/a | n/a | n/a |
| strings | 0.081 | 0.080 | 0.071 | 0.101 | 0.454 | 0.032 | 46.3 | 46.5 | 34.8 | 21.6 | 139.5 | 20.1 |
| tasks | 5.288 | 4.961 | n/a | n/a | n/a | n/a | 14.1 | 14.4 | n/a | n/a | n/a | n/a |
| url | 0.379 | 0.331 | n/a | n/a | n/a | n/a | 6.6 | 6.8 | n/a | n/a | n/a | n/a |
| wordfreq | 0.131 | 0.125 | 0.107 | 0.124 | n/a | n/a | 2.4 | 2.6 | 1.9 | 6.7 | n/a | n/a |

### Executed instructions (valgrind; the regression metric)

| benchmark | Orin C | Orin LLVM | C | Orin C/C | Orin LLVM/C | note |
|---|---:|---:|---:|---:|---:|---|
| appends | 60,396,257 | 43,975,557 | 18,927,362 | 3.19x | 2.32x |  |
| bintrees | 4,351,239,717 | 4,313,425,961 | 11,630,513,498 | 0.37x | 0.37x |  |
| bytesstr | 349,643,263 | 259,442,321 | 103,926,190 | 3.36x | 2.50x |  |
| fib | 3,200,255,443 | 2,342,472,329 | 2,780,168,020 | 1.15x | 0.84x |  |
| html | 1,578,539,376 | 1,388,947,352 | 1,521,579,597 | 1.04x | 0.91x |  |
| html_hand | 1,201,366,940 | 989,088,178 | n/a | n/a | n/a |  |
| http_parse | 1,507,219,848 | 1,363,867,918 | n/a | n/a | n/a |  |
| mapfreq | 1,014,961,827 | 996,989,254 | 682,001,898 | 1.49x | 1.46x |  |
| mutres | 2,470,217,971 | 2,030,196,310 | 267,648,838 | 9.23x | 7.59x |  |
| nbody | 464,252,874 | 768,198,865 | 386,175,662 | 1.20x | 1.99x |  |
| pqueue | 1,383,384,488 | 1,325,195,817 | 359,470,793 | 3.85x | 3.69x |  |
| qsort_func | 1,317,510,890 | 1,279,283,097 | 1,064,640,591 | 1.24x | 1.20x |  |
| qsort_inplace | 622,537,034 | 521,083,733 | 275,674,745 | 2.26x | 1.89x |  |
| sieve | 390,345,747 | 451,732,222 | 161,705,036 | 2.41x | 2.79x |  |
| sortedmap | 1,335,062,289 | 1,343,621,844 | n/a | n/a | n/a |  |
| streams | 1,173,822,977 | 1,173,802,851 | n/a | n/a | n/a |  |
| strings | 653,658,157 | 580,559,129 | 734,241,501 | 0.89x | 0.79x |  |
| tasks | n/a | n/a | n/a | n/a | n/a | llvm skipped: multi-threaded (20,000 tasks, channels): valgrind serialises threads, so the count would include scheduler waits; orin skipped: multi-threaded (20,000 tasks, channels): valgrind serialises threads, so the count would include scheduler waits |
| url | 4,584,662,794 | 4,368,675,430 | n/a | n/a | n/a |  |
| wordfreq | 755,666,521 | 708,712,087 | 860,830,657 | 0.88x | 0.82x |  |

### Parallel speedup (std:task; worker threads = first argument of the program)

| benchmark | threads | wall s (min-max) | CPU s (user+sys) | speedup | efficiency | CPU vs 1 thread | output |
|---|---:|---:|---:|---:|---:|---:|---|
| parallel_collatz | 1 | 0.542 (0.541-0.542) | 0.541 | 1.00x | 100 % | 1.00x | same |
| parallel_collatz | 2 | 0.319 (0.317-0.320) | 0.576 | 1.70x | 85 % | 1.06x | same |
| parallel_collatz | 4 | 0.208 (0.207-0.211) | 0.699 | 2.60x | 65 % | 1.29x | same |
| streams_parallel | 1 | 0.529 (0.527-0.532) | 0.529 | 1.00x | 100 % | 1.00x | same |
| streams_parallel | 2 | 0.279 (0.279-0.280) | 0.532 | 1.90x | 95 % | 1.01x | same |
| streams_parallel | 4 | 0.175 (0.175-0.178) | 0.621 | 3.02x | 76 % | 1.17x | same |

Speedup = wall(1 thread) / wall(n); efficiency = speedup / n. CPU time that grows with n is overhead or oversubscription (more threads than free cores).

### Self-compile (orin2 compiles compiler/main.or)

| wall s (min-max) | CPU s | peak RSS MiB | instructions | output identical to stage2.c |
|---:|---:|---:|---:|---|
| 2.712 (2.700-2.755) | 4.835 | 395.4 | 28,541,664,196 | yes |


## All runs

| date | commit | ref | self-compile instructions | self-compile wall s | file |
|---|---|---|---:|---:|---|
| 2026-12-14T20:39:35Z | `7635a6de4b` | main | 28,541,664,196 | 2.712 | [json](history/2026-12-14-7635a6de4ba0.json) |
| 2026-12-13T19:02:02Z | `7635a6de4b` | main | 28,542,747,328 | 2.409 | [json](history/2026-12-13-7635a6de4ba0.json) |
| 2026-12-12T19:30:42Z | `7635a6de4b` | main | 28,542,421,476 | 2.562 | [json](history/2026-12-12-7635a6de4ba0.json) |
| 2026-12-11T20:42:17Z | `7635a6de4b` | main | 28,542,565,402 | 2.630 | [json](history/2026-12-11-7635a6de4ba0.json) |
| 2026-12-10T19:28:12Z | `7635a6de4b` | main | 28,543,148,739 | 2.622 | [json](history/2026-12-10-7635a6de4ba0.json) |
| 2026-12-09T17:53:49Z | `7635a6de4b` | main | 28,542,402,616 | 2.701 | [json](history/2026-12-09-7635a6de4ba0.json) |
| 2026-12-08T15:25:34Z | `7635a6de4b` | main | 28,542,799,766 | 2.650 | [json](history/2026-12-08-7635a6de4ba0.json) |
| 2026-12-07T14:52:19Z | `7635a6de4b` | main | 28,542,593,312 | 2.322 | [json](history/2026-12-07-7635a6de4ba0.json) |
| 2026-12-06T13:04:43Z | `7635a6de4b` | main | 28,542,898,831 | 2.213 | [json](history/2026-12-06-7635a6de4ba0.json) |
| 2026-12-05T13:11:26Z | `7635a6de4b` | main | 28,542,554,906 | 2.340 | [json](history/2026-12-05-7635a6de4ba0.json) |
| 2026-12-04T05:24:46Z | `7635a6de4b` | main | 28,542,618,674 | 2.280 | [json](history/2026-12-04-7635a6de4ba0.json) |
| 2026-12-03T03:37:33Z | `7635a6de4b` | main | 28,543,303,797 | 2.256 | [json](history/2026-12-03-7635a6de4ba0.json) |
| 2026-12-01T22:26:18Z | `7635a6de4b` | main | 28,543,155,475 | 2.437 | [json](history/2026-12-01-7635a6de4ba0.json) |
| 2026-11-30T15:08:19Z | `7635a6de4b` | main | 28,542,955,671 | 2.532 | [json](history/2026-11-30-7635a6de4ba0.json) |
| 2026-11-29T13:12:30Z | `7635a6de4b` | main | 28,542,044,018 | 2.343 | [json](history/2026-11-29-7635a6de4ba0.json) |
| 2026-11-28T12:56:12Z | `7635a6de4b` | main | 28,543,020,520 | 2.570 | [json](history/2026-11-28-7635a6de4ba0.json) |
| 2026-11-27T13:44:04Z | `7635a6de4b` | main | 28,542,429,772 | 2.648 | [json](history/2026-11-27-7635a6de4ba0.json) |
| 2026-11-26T13:46:49Z | `7635a6de4b` | main | 28,541,958,585 | 2.661 | [json](history/2026-11-26-7635a6de4ba0.json) |
| 2026-11-25T14:07:56Z | `7635a6de4b` | main | 28,542,896,819 | 2.634 | [json](history/2026-11-25-7635a6de4ba0.json) |
| 2026-11-24T14:46:25Z | `7635a6de4b` | main | 28,543,458,173 | 2.596 | [json](history/2026-11-24-7635a6de4ba0.json) |
| 2026-11-23T14:16:00Z | `7635a6de4b` | main | 28,541,497,326 | 2.347 | [json](history/2026-11-23-7635a6de4ba0.json) |
| 2026-11-22T12:32:41Z | `7635a6de4b` | main | 28,542,696,623 | 2.347 | [json](history/2026-11-22-7635a6de4ba0.json) |
| 2026-11-21T12:19:24Z | `7635a6de4b` | main | 28,542,569,621 | 2.450 | [json](history/2026-11-21-7635a6de4ba0.json) |
| 2026-11-20T12:44:53Z | `7635a6de4b` | main | 28,541,523,709 | 2.611 | [json](history/2026-11-20-7635a6de4ba0.json) |
| 2026-11-18T12:53:40Z | `7635a6de4b` | main | 28,542,480,299 | 2.742 | [json](history/2026-11-18-7635a6de4ba0.json) |
| 2026-11-17T12:57:26Z | `7635a6de4b` | main | 28,543,095,342 | 2.282 | [json](history/2026-11-17-7635a6de4ba0.json) |
| 2026-11-16T12:34:51Z | `7635a6de4b` | main | 28,541,439,702 | 1.930 | [json](history/2026-11-16-7635a6de4ba0.json) |
| 2026-11-15T11:54:27Z | `7635a6de4b` | main | 28,542,663,271 | 1.858 | [json](history/2026-11-15-7635a6de4ba0.json) |
| 2026-11-14T11:29:07Z | `7635a6de4b` | main | 28,541,943,893 | 2.378 | [json](history/2026-11-14-7635a6de4ba0.json) |
| 2026-11-13T12:02:42Z | `7635a6de4b` | main | 28,542,382,986 | 2.218 | [json](history/2026-11-13-7635a6de4ba0.json) |
| 2026-11-12T12:22:16Z | `7635a6de4b` | main | 28,542,960,948 | 2.473 | [json](history/2026-11-12-7635a6de4ba0.json) |
| 2026-11-11T11:53:47Z | `7635a6de4b` | main | 28,542,808,219 | 2.327 | [json](history/2026-11-11-7635a6de4ba0.json) |
| 2026-11-10T12:19:35Z | `7635a6de4b` | main | 28,542,948,040 | 2.345 | [json](history/2026-11-10-7635a6de4ba0.json) |
| 2026-11-09T12:46:20Z | `7635a6de4b` | main | 28,542,360,770 | 2.228 | [json](history/2026-11-09-7635a6de4ba0.json) |
| 2026-11-08T11:13:42Z | `7635a6de4b` | main | 28,542,100,863 | 2.306 | [json](history/2026-11-08-7635a6de4ba0.json) |
| 2026-11-07T11:05:37Z | `7635a6de4b` | main | 28,542,838,708 | 2.349 | [json](history/2026-11-07-7635a6de4ba0.json) |
| 2026-11-06T12:14:12Z | `7635a6de4b` | main | 28,542,494,981 | 2.629 | [json](history/2026-11-06-7635a6de4ba0.json) |
| 2026-11-05T12:03:31Z | `7635a6de4b` | main | 28,542,603,064 | 2.304 | [json](history/2026-11-05-7635a6de4ba0.json) |
| 2026-11-04T12:01:20Z | `7635a6de4b` | main | 28,542,780,461 | 2.352 | [json](history/2026-11-04-7635a6de4ba0.json) |
| 2026-11-03T11:46:50Z | `7635a6de4b` | main | 28,542,833,519 | 1.976 | [json](history/2026-11-03-7635a6de4ba0.json) |
| 2026-11-02T12:12:00Z | `7635a6de4b` | main | 28,930,351,842 | 2.587 | [json](history/2026-11-02-7635a6de4ba0.json) |
| 2026-11-01T11:15:45Z | `7635a6de4b` | main | 28,919,490,355 | 2.724 | [json](history/2026-11-01-7635a6de4ba0.json) |
| 2026-10-31T10:26:16Z | `7635a6de4b` | main | 28,907,840,339 | 2.912 | [json](history/2026-10-31-7635a6de4ba0.json) |
| 2026-10-30T10:52:47Z | `7635a6de4b` | main | 28,929,137,893 | 2.245 | [json](history/2026-10-30-7635a6de4ba0.json) |
| 2026-10-29T10:57:02Z | `7635a6de4b` | main | 28,928,714,860 | 2.725 | [json](history/2026-10-29-7635a6de4ba0.json) |
| 2026-10-28T10:34:30Z | `7635a6de4b` | main | 28,927,700,571 | 2.775 | [json](history/2026-10-28-7635a6de4ba0.json) |
| 2026-10-27T09:54:38Z | `7635a6de4b` | main | 28,929,325,676 | 2.422 | [json](history/2026-10-27-7635a6de4ba0.json) |
| 2026-10-26T09:51:57Z | `7635a6de4b` | main | 28,898,057,347 | 2.328 | [json](history/2026-10-26-7635a6de4ba0.json) |
| 2026-10-25T09:10:57Z | `7635a6de4b` | main | 28,925,568,576 | 2.594 | [json](history/2026-10-25-7635a6de4ba0.json) |
| 2026-10-24T08:51:56Z | `7635a6de4b` | main | 28,924,241,295 | 2.708 | [json](history/2026-10-24-7635a6de4ba0.json) |
| 2026-10-23T09:21:38Z | `7635a6de4b` | main | 28,928,848,177 | 2.577 | [json](history/2026-10-23-7635a6de4ba0.json) |
| 2026-10-22T09:18:06Z | `7635a6de4b` | main | 28,927,908,288 | 1.939 | [json](history/2026-10-22-7635a6de4ba0.json) |
| 2026-10-21T09:16:22Z | `7635a6de4b` | main | 28,929,128,127 | 2.146 | [json](history/2026-10-21-7635a6de4ba0.json) |
| 2026-10-20T09:21:19Z | `7635a6de4b` | main | 28,924,224,488 | 2.688 | [json](history/2026-10-20-7635a6de4ba0.json) |
| 2026-10-19T09:49:07Z | `7635a6de4b` | main | 28,920,330,777 | 2.632 | [json](history/2026-10-19-7635a6de4ba0.json) |
| 2026-10-18T08:43:59Z | `7635a6de4b` | main | 28,927,449,240 | 2.360 | [json](history/2026-10-18-7635a6de4ba0.json) |
| 2026-10-17T08:29:19Z | `d0a17a9682` | main | 26,314,861,202 | 2.370 | [json](history/2026-10-17-d0a17a968285.json) |
| 2026-10-16T08:55:17Z | `9f83f16af4` | main | 24,496,056,957 | 2.438 | [json](history/2026-10-16-9f83f16af402.json) |
| 2026-10-14T17:32:27Z | `f837889af7` | main | 35,729,157,194 | 3.937 | [json](history/2026-10-14-f837889af7a9.json) |
