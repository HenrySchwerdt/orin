# Orin benchmark history

Written by `.github/workflows/bench.yml` (nightly and manual runs on `main`); one JSON file per run in [`history/`](history/), charts rendered by `tooling/benchmarks` (`bench-report render`, no external services). The same data as a stand-alone page: [`report.html`](report.html). Metrics and methodology: `docs/benchmarks.md` on `main`. Do not edit this branch by hand.

68 runs, 2026-10-14 to 2026-12-24. Latest: [`7635a6de4b`](https://github.com/HenrySchwerdt/orin/commit/7635a6de4ba00d5f68f1c6355860428eaad22201).

Instruction counts are the regression metric: they are deterministic for single-threaded programs, while wall time on a shared runner moves by 10-25 % between identical binaries.

![Orin to C wall-time ratio per benchmark over time](charts/ratio_wall.svg)

![Orin to C executed-instruction ratio per benchmark over time](charts/ratio_instructions.svg)

![Self-compile instructions and wall time over time](charts/selfcompile.svg)

![Parallel speedup by worker threads](charts/parallel.svg)

## Latest run


Commit `7635a6de4b` (main), 2026-12-24T11:23:11Z. Machine: AMD EPYC 9V74 80-Core Processor, 4 cores, 15.6 GiB, Linux-7.0.0-1024-azure-x86_64-with-glibc2.43. Runs per cell: 5 (median after one warm-up).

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
| appends | 0.007 (0.007-0.007) | 0.006 (0.006-0.006) | 0.004 (0.004-0.004) | 0.008 (0.008-0.009) | 0.063 (0.059-0.073) | 0.003 (0.003-0.011) |
| bintrees | 0.337 (0.336-0.338) | 0.322 (0.320-0.341) | 0.807 (0.804-0.834) | 0.970 (0.965-0.981) | 0.282 (0.278-0.304) | 0.962 (0.953-0.970) |
| bytesstr | 0.031 (0.031-0.032) | 0.028 (0.027-0.029) | 0.018 (0.018-0.021) | 0.008 (0.007-0.009) | 0.079 (0.076-0.162) | 0.033 (0.032-0.033) |
| fib | 0.226 (0.216-0.312) | 0.273 (0.272-0.310) | 0.134 (0.133-0.154) | 0.516 (0.514-0.521) | 0.336 (0.323-0.416) | 0.271 (0.271-0.272) |
| html | 0.126 (0.125-0.170) | 0.103 (0.101-0.140) | 0.134 (0.133-0.134) | 0.181 (0.177-0.186) | n/a | n/a |
| html_hand | 0.104 (0.103-0.106) | 0.082 (0.081-0.083) | n/a | n/a | n/a | n/a |
| http_parse | 0.093 (0.092-0.100) | 0.081 (0.081-0.259) | n/a | n/a | n/a | n/a |
| mapfreq | 0.122 (0.121-0.123) | 0.122 (0.121-0.123) | 0.067 (0.066-0.067) | 0.091 (0.089-0.092) | n/a | n/a |
| mutres | 0.144 (0.144-0.147) | 0.116 (0.116-0.117) | 0.032 (0.032-0.033) | 0.037 (0.036-0.037) | 0.072 (0.071-0.074) | 0.033 (0.032-0.033) |
| nbody | 0.055 (0.055-0.090) | 0.064 (0.064-0.083) | 0.064 (0.064-0.064) | 0.071 (0.069-0.072) | n/a | n/a |
| pqueue | 0.131 (0.125-0.137) | 0.108 (0.104-0.117) | 0.063 (0.061-0.164) | 0.164 (0.161-0.166) | 0.206 (0.198-0.220) | 0.076 (0.076-0.081) |
| qsort_func | 0.179 (0.178-0.179) | 0.182 (0.181-0.183) | 0.163 (0.162-0.172) | 0.319 (0.315-0.344) | n/a | n/a |
| qsort_inplace | 0.100 (0.099-0.106) | 0.107 (0.105-0.108) | 0.075 (0.075-0.076) | 0.094 (0.090-0.098) | n/a | n/a |
| sieve | 0.109 (0.107-0.112) | 0.108 (0.103-0.112) | 0.096 (0.095-0.102) | 0.217 (0.210-0.277) | 0.168 (0.158-0.304) | 0.113 (0.113-0.114) |
| sortedmap | 0.211 (0.206-0.212) | 0.218 (0.215-0.223) | n/a | n/a | n/a | n/a |
| streams | 0.100 (0.100-0.100) | 0.101 (0.100-0.106) | n/a | n/a | n/a | n/a |
| strings | 0.066 (0.065-0.066) | 0.066 (0.065-0.066) | 0.063 (0.062-0.064) | 0.059 (0.057-0.064) | 0.198 (0.198-0.234) | 0.026 (0.026-0.027) |
| tasks | 3.320 (3.315-3.450) | 3.306 (3.294-3.337) | n/a | n/a | n/a | n/a |
| url | 0.293 (0.291-0.295) | 0.265 (0.256-0.274) | n/a | n/a | n/a | n/a |
| wordfreq | 0.097 (0.097-0.102) | 0.096 (0.095-0.120) | 0.092 (0.092-0.092) | 0.096 (0.094-0.127) | n/a | n/a |

### Ratio to C (wall-time median; lower is better, 1.00x = as fast as C)

| benchmark | Orin C/C | Orin LLVM/C | Go/C | Java/C | Rust/C |
|---|---:|---:|---:|---:|---:|
| appends | 1.87x | 1.57x | 2.20x | 16.51x | 0.89x |
| bintrees | 0.42x | 0.40x | 1.20x | 0.35x | 1.19x |
| bytesstr | 1.74x | 1.54x | 0.44x | 4.35x | 1.82x |
| fib | 1.69x | 2.04x | 3.86x | 2.51x | 2.03x |
| html | 0.94x | 0.77x | 1.36x | n/a | n/a |
| html_hand | n/a | n/a | n/a | n/a | n/a |
| http_parse | n/a | n/a | n/a | n/a | n/a |
| mapfreq | 1.84x | 1.83x | 1.36x | n/a | n/a |
| mutres | 4.51x | 3.64x | 1.15x | 2.25x | 1.03x |
| nbody | 0.85x | 1.00x | 1.11x | n/a | n/a |
| pqueue | 2.08x | 1.72x | 2.61x | 3.27x | 1.21x |
| qsort_func | 1.10x | 1.12x | 1.96x | n/a | n/a |
| qsort_inplace | 1.33x | 1.42x | 1.25x | n/a | n/a |
| sieve | 1.14x | 1.13x | 2.27x | 1.76x | 1.18x |
| sortedmap | n/a | n/a | n/a | n/a | n/a |
| streams | n/a | n/a | n/a | n/a | n/a |
| strings | 1.04x | 1.04x | 0.95x | 3.15x | 0.42x |
| tasks | n/a | n/a | n/a | n/a | n/a |
| url | n/a | n/a | n/a | n/a | n/a |
| wordfreq | 1.05x | 1.04x | 1.04x | n/a | n/a |

### CPU time (user + sys, median s) and peak RSS (MiB)

| benchmark | orin CPU | llvm CPU | c CPU | go CPU | java CPU | rust CPU | orin RSS | llvm RSS | c RSS | go RSS | java RSS | rust RSS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| appends | 0.007 | 0.006 | 0.004 | 0.011 | 0.093 | 0.003 | 4.8 | 5.0 | 4.8 | 8.9 | 48.2 | 5.2 |
| bintrees | 0.336 | 0.322 | 0.807 | 2.058 | 0.323 | 0.961 | 17.7 | 17.8 | 9.6 | 12.2 | 301.3 | 10.1 |
| bytesstr | 0.031 | 0.027 | 0.018 | 0.012 | 0.094 | 0.033 | 11.6 | 11.9 | 11.6 | 6.3 | 103.5 | 5.0 |
| fib | 0.219 | 0.272 | 0.133 | 0.518 | 0.345 | 0.271 | 1.6 | 1.9 | 1.5 | 1.7 | 38.8 | 2.1 |
| html | 0.125 | 0.103 | 0.133 | 0.236 | n/a | n/a | 4.0 | 4.2 | 2.1 | 7.6 | n/a | n/a |
| html_hand | 0.104 | 0.082 | n/a | n/a | n/a | n/a | 2.7 | 2.9 | n/a | n/a | n/a | n/a |
| http_parse | 0.093 | 0.081 | n/a | n/a | n/a | n/a | 1.8 | 2.1 | n/a | n/a | n/a | n/a |
| mapfreq | 0.122 | 0.121 | 0.066 | 0.100 | n/a | n/a | 11.2 | 11.4 | 5.0 | 7.6 | n/a | n/a |
| mutres | 0.144 | 0.116 | 0.032 | 0.037 | 0.095 | 0.033 | 1.7 | 1.9 | 1.5 | 1.8 | 39.3 | 2.1 |
| nbody | 0.054 | 0.064 | 0.064 | 0.072 | n/a | n/a | 1.9 | 1.9 | 1.9 | 1.7 | n/a | n/a |
| pqueue | 0.126 | 0.108 | 0.063 | 0.172 | 0.257 | 0.076 | 6.3 | 6.5 | 4.8 | 14.9 | 62.4 | 5.2 |
| qsort_func | 0.178 | 0.182 | 0.163 | 0.393 | n/a | n/a | 36.4 | 36.6 | 22.0 | 39.2 | n/a | n/a |
| qsort_inplace | 0.100 | 0.107 | 0.075 | 0.107 | n/a | n/a | 16.9 | 17.2 | 16.8 | 29.0 | n/a | n/a |
| sieve | 0.108 | 0.108 | 0.095 | 0.324 | 0.190 | 0.113 | 77.9 | 78.2 | 77.7 | 231.7 | 116.2 | 78.4 |
| sortedmap | 0.211 | 0.218 | n/a | n/a | n/a | n/a | 11.3 | 11.5 | n/a | n/a | n/a | n/a |
| streams | 0.099 | 0.101 | n/a | n/a | n/a | n/a | 39.8 | 40.1 | n/a | n/a | n/a | n/a |
| strings | 0.065 | 0.065 | 0.063 | 0.076 | 0.371 | 0.026 | 46.3 | 46.6 | 34.8 | 23.1 | 139.6 | 20.0 |
| tasks | 3.926 | 3.894 | n/a | n/a | n/a | n/a | 14.1 | 14.3 | n/a | n/a | n/a | n/a |
| url | 0.293 | 0.264 | n/a | n/a | n/a | n/a | 6.6 | 6.7 | n/a | n/a | n/a | n/a |
| wordfreq | 0.097 | 0.095 | 0.092 | 0.097 | n/a | n/a | 2.4 | 2.5 | 1.9 | 6.5 | n/a | n/a |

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
| parallel_collatz | 1 | 0.420 (0.420-0.421) | 0.420 | 1.00x | 100 % | 1.00x | same |
| parallel_collatz | 2 | 0.249 (0.247-0.278) | 0.448 | 1.69x | 84 % | 1.07x | same |
| parallel_collatz | 4 | 0.161 (0.160-0.162) | 0.543 | 2.60x | 65 % | 1.29x | same |
| streams_parallel | 1 | 0.413 (0.411-0.414) | 0.412 | 1.00x | 100 % | 1.00x | same |
| streams_parallel | 2 | 0.217 (0.216-0.218) | 0.413 | 1.91x | 95 % | 1.00x | same |
| streams_parallel | 4 | 0.136 (0.136-0.137) | 0.482 | 3.04x | 76 % | 1.17x | same |

Speedup = wall(1 thread) / wall(n); efficiency = speedup / n. CPU time that grows with n is overhead or oversubscription (more threads than free cores).

### Self-compile (orin2 compiles compiler/main.or)

| wall s (min-max) | CPU s | peak RSS MiB | instructions | output identical to stage2.c |
|---:|---:|---:|---:|---|
| 2.393 (2.370-2.506) | 4.030 | 394.8 | 28,542,808,945 | yes |


## All runs

| date | commit | ref | self-compile instructions | self-compile wall s | file |
|---|---|---|---:|---:|---|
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
