# Orin benchmark history

Written by `.github/workflows/bench.yml` (nightly and manual runs on `main`); one JSON file per run in [`history/`](history/), charts rendered by `tooling/benchmarks` (`bench-report render`, no external services). The same data as a stand-alone page: [`report.html`](report.html). Metrics and methodology: `docs/benchmarks.md` on `main`. Do not edit this branch by hand.

69 runs, 2026-10-14 to 2026-12-25. Latest: [`7635a6de4b`](https://github.com/HenrySchwerdt/orin/commit/7635a6de4ba00d5f68f1c6355860428eaad22201).

Instruction counts are the regression metric: they are deterministic for single-threaded programs, while wall time on a shared runner moves by 10-25 % between identical binaries.

![Orin to C wall-time ratio per benchmark over time](charts/ratio_wall.svg)

![Orin to C executed-instruction ratio per benchmark over time](charts/ratio_instructions.svg)

![Self-compile instructions and wall time over time](charts/selfcompile.svg)

![Parallel speedup by worker threads](charts/parallel.svg)

## Latest run


Commit `7635a6de4b` (main), 2026-12-25T11:28:20Z. Machine: AMD EPYC 9V45 96-Core Processor, 4 cores, 15.6 GiB, Linux-7.0.0-1024-azure-x86_64-with-glibc2.43. Runs per cell: 5 (median after one warm-up).

<details><summary>Tool versions</summary>

- cc: `cc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`
- clang: `Ubuntu clang version 21.1.8 (6ubuntu1)`
- go: `go version go1.24.13 linux/amd64`
- java: `openjdk version "21.0.13.1" 2026-11-17 LTS`
- python: `3.14.4`
- rustc: `rustc 1.101.0 (4fe83d837 2026-12-22)`
- valgrind: `valgrind-3.26.0`

</details>

### Wall time, seconds (median; min-max)

| benchmark | Orin (C backend) | Orin (LLVM backend) | C | Go | Java | Rust |
|---|---:|---:|---:|---:|---:|---:|
| appends | 0.005 (0.005-0.005) | 0.004 (0.004-0.004) | 0.003 (0.003-0.003) | 0.006 (0.005-0.006) | 0.044 (0.043-0.053) | 0.003 (0.003-0.003) |
| bintrees | 0.226 (0.222-0.230) | 0.221 (0.219-0.222) | 0.555 (0.552-0.560) | 0.677 (0.675-0.684) | 0.207 (0.201-0.210) | 0.658 (0.651-0.666) |
| bytesstr | 0.023 (0.023-0.023) | 0.019 (0.019-0.019) | 0.014 (0.014-0.015) | 0.005 (0.005-0.006) | 0.072 (0.069-0.076) | 0.028 (0.028-0.028) |
| fib | 0.176 (0.175-0.179) | 0.181 (0.178-0.184) | 0.088 (0.087-0.088) | 0.351 (0.349-0.354) | 0.255 (0.250-0.259) | 0.199 (0.198-0.201) |
| html | 0.087 (0.086-0.088) | 0.069 (0.068-0.072) | 0.083 (0.082-0.083) | 0.128 (0.126-0.132) | n/a | n/a |
| html_hand | 0.070 (0.066-0.071) | 0.052 (0.051-0.055) | n/a | n/a | n/a | n/a |
| http_parse | 0.064 (0.064-0.066) | 0.054 (0.054-0.055) | n/a | n/a | n/a | n/a |
| mapfreq | 0.089 (0.088-0.089) | 0.088 (0.087-0.088) | 0.043 (0.042-0.044) | 0.062 (0.062-0.064) | n/a | n/a |
| mutres | 0.089 (0.088-0.094) | 0.072 (0.072-0.073) | 0.021 (0.021-0.023) | 0.022 (0.021-0.023) | 0.053 (0.051-0.054) | 0.024 (0.024-0.025) |
| nbody | 0.040 (0.040-0.045) | 0.042 (0.042-0.042) | 0.045 (0.045-0.045) | 0.054 (0.054-0.054) | n/a | n/a |
| pqueue | 0.085 (0.085-0.085) | 0.069 (0.069-0.069) | 0.045 (0.045-0.046) | 0.121 (0.118-0.125) | 0.148 (0.143-0.150) | 0.051 (0.051-0.052) |
| qsort_func | 0.140 (0.139-0.141) | 0.141 (0.140-0.142) | 0.130 (0.129-0.131) | 0.231 (0.225-0.239) | n/a | n/a |
| qsort_inplace | 0.079 (0.079-0.080) | 0.077 (0.077-0.078) | 0.067 (0.066-0.068) | 0.078 (0.075-0.078) | n/a | n/a |
| sieve | 0.074 (0.072-0.074) | 0.069 (0.068-0.069) | 0.066 (0.066-0.067) | 0.155 (0.135-0.160) | 0.112 (0.110-0.116) | 0.068 (0.067-0.068) |
| sortedmap | 0.142 (0.141-0.143) | 0.147 (0.146-0.148) | n/a | n/a | n/a | n/a |
| streams | 0.075 (0.075-0.077) | 0.067 (0.067-0.067) | n/a | n/a | n/a | n/a |
| strings | 0.045 (0.045-0.046) | 0.043 (0.042-0.044) | 0.041 (0.041-0.042) | 0.041 (0.036-0.044) | 0.162 (0.161-0.165) | 0.017 (0.017-0.017) |
| tasks | 2.650 (2.626-2.705) | 2.604 (2.570-2.637) | n/a | n/a | n/a | n/a |
| url | 0.189 (0.188-0.192) | 0.168 (0.166-0.170) | n/a | n/a | n/a | n/a |
| wordfreq | 0.072 (0.072-0.072) | 0.069 (0.068-0.071) | 0.059 (0.059-0.060) | 0.074 (0.073-0.074) | n/a | n/a |

### Ratio to C (wall-time median; lower is better, 1.00x = as fast as C)

| benchmark | Orin C/C | Orin LLVM/C | Go/C | Java/C | Rust/C |
|---|---:|---:|---:|---:|---:|
| appends | 1.45x | 1.16x | 1.82x | 13.18x | 0.77x |
| bintrees | 0.41x | 0.40x | 1.22x | 0.37x | 1.19x |
| bytesstr | 1.63x | 1.38x | 0.38x | 5.15x | 2.01x |
| fib | 2.00x | 2.07x | 4.01x | 2.91x | 2.27x |
| html | 1.05x | 0.83x | 1.54x | n/a | n/a |
| html_hand | n/a | n/a | n/a | n/a | n/a |
| http_parse | n/a | n/a | n/a | n/a | n/a |
| mapfreq | 2.05x | 2.03x | 1.44x | n/a | n/a |
| mutres | 4.20x | 3.41x | 1.03x | 2.51x | 1.14x |
| nbody | 0.88x | 0.93x | 1.20x | n/a | n/a |
| pqueue | 1.87x | 1.52x | 2.66x | 3.25x | 1.13x |
| qsort_func | 1.08x | 1.09x | 1.78x | n/a | n/a |
| qsort_inplace | 1.18x | 1.16x | 1.17x | n/a | n/a |
| sieve | 1.11x | 1.04x | 2.34x | 1.69x | 1.02x |
| sortedmap | n/a | n/a | n/a | n/a | n/a |
| streams | n/a | n/a | n/a | n/a | n/a |
| strings | 1.11x | 1.04x | 1.00x | 3.96x | 0.42x |
| tasks | n/a | n/a | n/a | n/a | n/a |
| url | n/a | n/a | n/a | n/a | n/a |
| wordfreq | 1.22x | 1.16x | 1.24x | n/a | n/a |

### CPU time (user + sys, median s) and peak RSS (MiB)

| benchmark | orin CPU | llvm CPU | c CPU | go CPU | java CPU | rust CPU | orin RSS | llvm RSS | c RSS | go RSS | java RSS | rust RSS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| appends | 0.005 | 0.004 | 0.003 | 0.008 | 0.069 | 0.002 | 4.8 | 5.0 | 4.8 | 7.9 | 48.0 | 5.2 |
| bintrees | 0.225 | 0.220 | 0.554 | 1.455 | 0.237 | 0.658 | 17.7 | 17.8 | 9.6 | 13.3 | 301.2 | 10.0 |
| bytesstr | 0.022 | 0.019 | 0.014 | 0.007 | 0.080 | 0.028 | 11.7 | 11.9 | 11.6 | 6.4 | 103.3 | 5.0 |
| fib | 0.175 | 0.181 | 0.087 | 0.352 | 0.261 | 0.199 | 1.6 | 1.9 | 1.5 | 1.7 | 38.9 | 2.1 |
| html | 0.087 | 0.068 | 0.083 | 0.171 | n/a | n/a | 4.0 | 4.2 | 2.1 | 7.7 | n/a | n/a |
| html_hand | 0.069 | 0.052 | n/a | n/a | n/a | n/a | 2.7 | 2.9 | n/a | n/a | n/a | n/a |
| http_parse | 0.064 | 0.054 | n/a | n/a | n/a | n/a | 1.8 | 2.0 | n/a | n/a | n/a | n/a |
| mapfreq | 0.088 | 0.087 | 0.042 | 0.069 | n/a | n/a | 11.2 | 11.4 | 5.0 | 7.4 | n/a | n/a |
| mutres | 0.089 | 0.072 | 0.021 | 0.022 | 0.072 | 0.024 | 1.7 | 1.9 | 1.5 | 1.9 | 39.3 | 2.1 |
| nbody | 0.040 | 0.042 | 0.045 | 0.054 | n/a | n/a | 1.9 | 1.9 | 1.8 | 1.8 | n/a | n/a |
| pqueue | 0.085 | 0.069 | 0.045 | 0.125 | 0.187 | 0.051 | 6.3 | 6.5 | 4.8 | 14.7 | 62.3 | 5.2 |
| qsort_func | 0.140 | 0.140 | 0.129 | 0.281 | n/a | n/a | 36.4 | 36.6 | 22.0 | 36.8 | n/a | n/a |
| qsort_inplace | 0.079 | 0.077 | 0.067 | 0.086 | n/a | n/a | 16.9 | 17.1 | 16.8 | 24.5 | n/a | n/a |
| sieve | 0.073 | 0.069 | 0.066 | 0.258 | 0.130 | 0.067 | 77.9 | 78.2 | 77.7 | 231.7 | 116.2 | 78.4 |
| sortedmap | 0.142 | 0.147 | n/a | n/a | n/a | n/a | 11.3 | 11.6 | n/a | n/a | n/a | n/a |
| streams | 0.074 | 0.067 | n/a | n/a | n/a | n/a | 39.8 | 40.1 | n/a | n/a | n/a | n/a |
| strings | 0.045 | 0.042 | 0.041 | 0.052 | 0.311 | 0.017 | 46.3 | 46.5 | 34.8 | 23.2 | 139.5 | 20.1 |
| tasks | 3.102 | 3.030 | n/a | n/a | n/a | n/a | 14.1 | 14.4 | n/a | n/a | n/a | n/a |
| url | 0.189 | 0.168 | n/a | n/a | n/a | n/a | 6.6 | 6.9 | n/a | n/a | n/a | n/a |
| wordfreq | 0.072 | 0.069 | 0.059 | 0.075 | n/a | n/a | 2.4 | 2.7 | 1.9 | 6.5 | n/a | n/a |

### Executed instructions (valgrind; the regression metric)

| benchmark | Orin C | Orin LLVM | C | Orin C/C | Orin LLVM/C | note |
|---|---:|---:|---:|---:|---:|---|
| appends | 60,396,423 | 43,975,820 | 18,927,528 | 3.19x | 2.32x |  |
| bintrees | 4,351,239,883 | 4,313,426,224 | 11,630,513,664 | 0.37x | 0.37x |  |
| bytesstr | 349,643,429 | 259,442,584 | 103,926,356 | 3.36x | 2.50x |  |
| fib | 3,200,255,609 | 2,342,472,592 | 2,780,168,186 | 1.15x | 0.84x |  |
| html | 1,578,539,542 | 1,388,947,615 | 1,521,579,763 | 1.04x | 0.91x |  |
| html_hand | 1,201,367,106 | 989,088,441 | n/a | n/a | n/a |  |
| http_parse | 1,507,220,014 | 1,363,868,181 | n/a | n/a | n/a |  |
| mapfreq | 1,014,961,993 | 996,989,517 | 682,002,064 | 1.49x | 1.46x |  |
| mutres | 2,470,218,137 | 2,030,196,573 | 267,649,004 | 9.23x | 7.59x |  |
| nbody | 464,253,137 | 768,199,128 | 386,175,925 | 1.20x | 1.99x |  |
| pqueue | 1,383,384,654 | 1,325,196,080 | 359,470,959 | 3.85x | 3.69x |  |
| qsort_func | 1,317,511,056 | 1,279,283,360 | 1,064,640,757 | 1.24x | 1.20x |  |
| qsort_inplace | 622,537,200 | 521,083,996 | 275,674,911 | 2.26x | 1.89x |  |
| sieve | 390,345,913 | 451,732,485 | 161,705,202 | 2.41x | 2.79x |  |
| sortedmap | 1,335,062,455 | 1,343,622,107 | n/a | n/a | n/a |  |
| streams | 1,173,823,143 | 1,173,803,114 | n/a | n/a | n/a |  |
| strings | 653,658,323 | 580,559,392 | 734,241,667 | 0.89x | 0.79x |  |
| tasks | n/a | n/a | n/a | n/a | n/a | llvm skipped: multi-threaded (20,000 tasks, channels): valgrind serialises threads, so the count would include scheduler waits; orin skipped: multi-threaded (20,000 tasks, channels): valgrind serialises threads, so the count would include scheduler waits |
| url | 4,584,662,960 | 4,368,675,693 | n/a | n/a | n/a |  |
| wordfreq | 755,666,687 | 708,712,350 | 860,830,823 | 0.88x | 0.82x |  |

### Parallel speedup (std:task; worker threads = first argument of the program)

| benchmark | threads | wall s (min-max) | CPU s (user+sys) | speedup | efficiency | CPU vs 1 thread | output |
|---|---:|---:|---:|---:|---:|---:|---|
| parallel_collatz | 1 | 0.427 (0.425-0.432) | 0.427 | 1.00x | 100 % | 1.00x | same |
| parallel_collatz | 2 | 0.250 (0.249-0.251) | 0.454 | 1.70x | 85 % | 1.06x | same |
| parallel_collatz | 4 | 0.154 (0.152-0.156) | 0.525 | 2.77x | 69 % | 1.23x | same |
| streams_parallel | 1 | 0.416 (0.414-0.419) | 0.416 | 1.00x | 100 % | 1.00x | same |
| streams_parallel | 2 | 0.220 (0.218-0.220) | 0.422 | 1.89x | 95 % | 1.02x | same |
| streams_parallel | 4 | 0.138 (0.136-0.139) | 0.498 | 3.01x | 75 % | 1.20x | same |

Speedup = wall(1 thread) / wall(n); efficiency = speedup / n. CPU time that grows with n is overhead or oversubscription (more threads than free cores).

### Self-compile (orin2 compiles compiler/main.or)

| wall s (min-max) | CPU s | peak RSS MiB | instructions | output identical to stage2.c |
|---:|---:|---:|---:|---|
| 1.740 (1.730-1.766) | 2.869 | 395.2 | 28,541,377,010 | yes |


## All runs

| date | commit | ref | self-compile instructions | self-compile wall s | file |
|---|---|---|---:|---:|---|
| 2026-12-25T11:28:20Z | `7635a6de4b` | main | 28,541,377,010 | 1.740 | [json](history/2026-12-25-7635a6de4ba0.json) |
| 2026-12-24T11:23:11Z | `7635a6de4b` | main | 28,542,808,945 | 2.393 | [json](history/2026-12-24-7635a6de4ba0.json) |
| 2026-12-23T11:21:25Z | `7635a6de4b` | main | 28,541,999,389 | 1.772 | [json](history/2026-12-23-7635a6de4ba0.json) |
| 2026-12-22T11:09:54Z | `7635a6de4b` | main | 28,542,476,081 | 2.118 | [json](history/2026-12-22-7635a6de4ba0.json) |
| 2026-12-21T11:44:58Z | `7635a6de4b` | main | 28,542,526,109 | 2.545 | [json](history/2026-12-21-7635a6de4ba0.json) |
| 2026-12-20T10:05:15Z | `7635a6de4b` | main | 28,542,981,208 | 2.063 | [json](history/2026-12-20-7635a6de4ba0.json) |
| 2026-12-19T10:01:06Z | `7635a6de4b` | main | 28,542,556,607 | 1.882 | [json](history/2026-12-19-7635a6de4ba0.json) |
| 2026-12-18T10:31:20Z | `7635a6de4b` | main | 28,542,721,274 | 2.485 | [json](history/2026-12-18-7635a6de4ba0.json) |
| 2026-12-17T10:55:44Z | `7635a6de4b` | main | 28,542,211,058 | 1.903 | [json](history/2026-12-17-7635a6de4ba0.json) |
| 2026-12-16T15:15:10Z | `7635a6de4b` | main | 28,542,612,662 | 1.690 | [json](history/2026-12-16-7635a6de4ba0.json) |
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
