# Orin benchmark history

Written by `.github/workflows/bench.yml` (nightly and manual runs on `main`); one JSON file per run in [`history/`](history/), charts rendered by `tooling/benchmarks` (`bench-report render`, no external services). The same data as a stand-alone page: [`report.html`](report.html). Metrics and methodology: `docs/benchmarks.md` on `main`. Do not edit this branch by hand.

75 runs, 2026-10-14 to 2026-12-31. Latest: [`7635a6de4b`](https://github.com/HenrySchwerdt/orin/commit/7635a6de4ba00d5f68f1c6355860428eaad22201).

Instruction counts are the regression metric: they are deterministic for single-threaded programs, while wall time on a shared runner moves by 10-25 % between identical binaries.

![Orin to C wall-time ratio per benchmark over time](charts/ratio_wall.svg)

![Orin to C executed-instruction ratio per benchmark over time](charts/ratio_instructions.svg)

![Self-compile instructions and wall time over time](charts/selfcompile.svg)

![Parallel speedup by worker threads](charts/parallel.svg)

## Latest run


Commit `7635a6de4b` (main), 2026-12-31T12:06:14Z. Machine: AMD EPYC 9V45 96-Core Processor, 4 cores, 15.6 GiB, Linux-7.0.0-1024-azure-x86_64-with-glibc2.43. Runs per cell: 5 (median after one warm-up).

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
| appends | 0.005 (0.005-0.010) | 0.004 (0.004-0.005) | 0.004 (0.004-0.004) | 0.007 (0.006-0.007) | 0.064 (0.051-0.068) | 0.003 (0.003-0.003) |
| bintrees | 0.257 (0.253-0.269) | 0.256 (0.250-0.262) | 0.607 (0.597-0.612) | 0.780 (0.778-0.806) | 0.236 (0.235-0.240) | 0.736 (0.727-0.746) |
| bytesstr | 0.026 (0.025-0.031) | 0.022 (0.022-0.023) | 0.017 (0.016-0.017) | 0.006 (0.006-0.008) | 0.082 (0.081-0.090) | 0.032 (0.031-0.033) |
| fib | 0.200 (0.196-0.204) | 0.200 (0.197-0.200) | 0.098 (0.097-0.099) | 0.389 (0.385-0.399) | 0.282 (0.279-0.289) | 0.222 (0.218-0.228) |
| html | 0.097 (0.095-0.099) | 0.077 (0.074-0.077) | 0.093 (0.091-0.096) | 0.144 (0.136-0.147) | n/a | n/a |
| html_hand | 0.081 (0.080-0.082) | 0.057 (0.056-0.058) | n/a | n/a | n/a | n/a |
| http_parse | 0.071 (0.071-0.071) | 0.060 (0.060-0.061) | n/a | n/a | n/a | n/a |
| mapfreq | 0.105 (0.104-0.110) | 0.105 (0.103-0.109) | 0.049 (0.048-0.049) | 0.071 (0.071-0.071) | n/a | n/a |
| mutres | 0.099 (0.097-0.102) | 0.081 (0.080-0.085) | 0.023 (0.023-0.024) | 0.025 (0.024-0.025) | 0.070 (0.066-0.073) | 0.027 (0.027-0.028) |
| nbody | 0.044 (0.042-0.044) | 0.046 (0.046-0.053) | 0.050 (0.049-0.052) | 0.060 (0.059-0.060) | n/a | n/a |
| pqueue | 0.103 (0.101-0.104) | 0.086 (0.083-0.098) | 0.054 (0.053-0.054) | 0.140 (0.134-0.146) | 0.208 (0.198-0.225) | 0.061 (0.060-0.064) |
| qsort_func | 0.161 (0.159-0.164) | 0.159 (0.157-0.160) | 0.149 (0.147-0.154) | 0.277 (0.271-0.290) | n/a | n/a |
| qsort_inplace | 0.089 (0.089-0.091) | 0.086 (0.085-0.088) | 0.075 (0.073-0.075) | 0.090 (0.087-0.092) | n/a | n/a |
| sieve | 0.081 (0.080-0.082) | 0.076 (0.075-0.077) | 0.072 (0.072-0.075) | 0.152 (0.151-0.173) | 0.126 (0.126-0.132) | 0.074 (0.073-0.077) |
| sortedmap | 0.194 (0.173-0.234) | 0.184 (0.179-0.184) | n/a | n/a | n/a | n/a |
| streams | 0.085 (0.083-0.086) | 0.075 (0.075-0.077) | n/a | n/a | n/a | n/a |
| strings | 0.053 (0.052-0.054) | 0.050 (0.049-0.051) | 0.047 (0.046-0.047) | 0.048 (0.046-0.051) | 0.187 (0.179-0.191) | 0.021 (0.021-0.022) |
| tasks | 3.117 (3.043-3.133) | 3.066 (2.994-3.118) | n/a | n/a | n/a | n/a |
| url | 0.220 (0.218-0.224) | 0.190 (0.189-0.195) | n/a | n/a | n/a | n/a |
| wordfreq | 0.082 (0.080-0.084) | 0.078 (0.077-0.081) | 0.067 (0.067-0.068) | 0.084 (0.083-0.217) | n/a | n/a |

### Ratio to C (wall-time median; lower is better, 1.00x = as fast as C)

| benchmark | Orin C/C | Orin LLVM/C | Go/C | Java/C | Rust/C |
|---|---:|---:|---:|---:|---:|
| appends | 1.49x | 1.23x | 1.90x | 17.80x | 0.84x |
| bintrees | 0.42x | 0.42x | 1.28x | 0.39x | 1.21x |
| bytesstr | 1.56x | 1.33x | 0.37x | 4.87x | 1.88x |
| fib | 2.03x | 2.03x | 3.95x | 2.87x | 2.25x |
| html | 1.04x | 0.82x | 1.54x | n/a | n/a |
| html_hand | n/a | n/a | n/a | n/a | n/a |
| http_parse | n/a | n/a | n/a | n/a | n/a |
| mapfreq | 2.14x | 2.14x | 1.46x | n/a | n/a |
| mutres | 4.22x | 3.44x | 1.07x | 3.00x | 1.17x |
| nbody | 0.88x | 0.93x | 1.20x | n/a | n/a |
| pqueue | 1.92x | 1.60x | 2.61x | 3.89x | 1.13x |
| qsort_func | 1.08x | 1.07x | 1.85x | n/a | n/a |
| qsort_inplace | 1.19x | 1.16x | 1.20x | n/a | n/a |
| sieve | 1.12x | 1.05x | 2.10x | 1.75x | 1.02x |
| sortedmap | n/a | n/a | n/a | n/a | n/a |
| streams | n/a | n/a | n/a | n/a | n/a |
| strings | 1.12x | 1.05x | 1.02x | 3.96x | 0.45x |
| tasks | n/a | n/a | n/a | n/a | n/a |
| url | n/a | n/a | n/a | n/a | n/a |
| wordfreq | 1.22x | 1.16x | 1.25x | n/a | n/a |

### CPU time (user + sys, median s) and peak RSS (MiB)

| benchmark | orin CPU | llvm CPU | c CPU | go CPU | java CPU | rust CPU | orin RSS | llvm RSS | c RSS | go RSS | java RSS | rust RSS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| appends | 0.005 | 0.004 | 0.003 | 0.009 | 0.079 | 0.003 | 4.8 | 5.1 | 4.8 | 7.5 | 48.4 | 5.2 |
| bintrees | 0.257 | 0.256 | 0.605 | 1.664 | 0.275 | 0.736 | 17.6 | 17.8 | 9.6 | 13.0 | 301.3 | 10.0 |
| bytesstr | 0.026 | 0.022 | 0.017 | 0.008 | 0.095 | 0.031 | 11.6 | 11.9 | 11.6 | 6.4 | 104.6 | 5.1 |
| fib | 0.200 | 0.199 | 0.098 | 0.389 | 0.291 | 0.221 | 1.6 | 1.9 | 1.5 | 1.6 | 38.9 | 2.1 |
| html | 0.096 | 0.076 | 0.093 | 0.190 | n/a | n/a | 3.9 | 4.2 | 2.1 | 7.5 | n/a | n/a |
| html_hand | 0.080 | 0.057 | n/a | n/a | n/a | n/a | 2.7 | 2.8 | n/a | n/a | n/a | n/a |
| http_parse | 0.071 | 0.060 | n/a | n/a | n/a | n/a | 1.8 | 2.0 | n/a | n/a | n/a | n/a |
| mapfreq | 0.104 | 0.104 | 0.049 | 0.080 | n/a | n/a | 11.2 | 11.5 | 5.0 | 7.6 | n/a | n/a |
| mutres | 0.099 | 0.080 | 0.023 | 0.025 | 0.092 | 0.027 | 1.7 | 1.9 | 1.5 | 1.7 | 39.4 | 2.2 |
| nbody | 0.043 | 0.046 | 0.049 | 0.060 | n/a | n/a | 2.0 | 2.0 | 1.9 | 1.6 | n/a | n/a |
| pqueue | 0.103 | 0.085 | 0.053 | 0.145 | 0.258 | 0.060 | 6.3 | 6.5 | 4.8 | 14.7 | 62.1 | 5.2 |
| qsort_func | 0.161 | 0.159 | 0.149 | 0.335 | n/a | n/a | 36.4 | 36.6 | 22.0 | 36.9 | n/a | n/a |
| qsort_inplace | 0.089 | 0.086 | 0.074 | 0.102 | n/a | n/a | 17.0 | 17.1 | 16.8 | 24.6 | n/a | n/a |
| sieve | 0.081 | 0.075 | 0.072 | 0.255 | 0.150 | 0.074 | 77.9 | 78.2 | 77.7 | 185.9 | 116.4 | 78.5 |
| sortedmap | 0.193 | 0.183 | n/a | n/a | n/a | n/a | 11.2 | 11.6 | n/a | n/a | n/a | n/a |
| streams | 0.084 | 0.075 | n/a | n/a | n/a | n/a | 39.8 | 40.1 | n/a | n/a | n/a | n/a |
| strings | 0.053 | 0.049 | 0.047 | 0.061 | 0.360 | 0.021 | 46.3 | 46.5 | 34.8 | 23.4 | 139.4 | 20.1 |
| tasks | 3.567 | 3.437 | n/a | n/a | n/a | n/a | 14.2 | 14.3 | n/a | n/a | n/a | n/a |
| url | 0.220 | 0.189 | n/a | n/a | n/a | n/a | 6.5 | 6.7 | n/a | n/a | n/a | n/a |
| wordfreq | 0.081 | 0.077 | 0.067 | 0.085 | n/a | n/a | 2.4 | 2.6 | 1.9 | 6.5 | n/a | n/a |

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
| parallel_collatz | 1 | 0.464 (0.463-0.467) | 0.463 | 1.00x | 100 % | 1.00x | same |
| parallel_collatz | 2 | 0.271 (0.270-0.273) | 0.491 | 1.71x | 86 % | 1.06x | same |
| parallel_collatz | 4 | 0.173 (0.171-0.177) | 0.585 | 2.68x | 67 % | 1.26x | same |
| streams_parallel | 1 | 0.457 (0.454-0.461) | 0.456 | 1.00x | 100 % | 1.00x | same |
| streams_parallel | 2 | 0.245 (0.236-0.251) | 0.469 | 1.87x | 93 % | 1.03x | same |
| streams_parallel | 4 | 0.152 (0.150-0.153) | 0.548 | 3.01x | 75 % | 1.20x | same |

Speedup = wall(1 thread) / wall(n); efficiency = speedup / n. CPU time that grows with n is overhead or oversubscription (more threads than free cores).

### Self-compile (orin2 compiles compiler/main.or)

| wall s (min-max) | CPU s | peak RSS MiB | instructions | output identical to stage2.c |
|---:|---:|---:|---:|---|
| 2.176 (2.141-2.204) | 3.451 | 395.0 | 28,542,984,790 | yes |


## All runs

| date | commit | ref | self-compile instructions | self-compile wall s | file |
|---|---|---|---:|---:|---|
| 2026-12-31T12:06:14Z | `7635a6de4b` | main | 28,542,984,790 | 2.176 | [json](history/2026-12-31-7635a6de4ba0.json) |
| 2026-12-30T11:48:17Z | `7635a6de4b` | main | 28,542,217,345 | 2.240 | [json](history/2026-12-30-7635a6de4ba0.json) |
| 2026-12-29T12:12:28Z | `7635a6de4b` | main | 28,543,089,239 | 2.330 | [json](history/2026-12-29-7635a6de4ba0.json) |
| 2026-12-28T13:02:27Z | `7635a6de4b` | main | 28,542,453,774 | 2.643 | [json](history/2026-12-28-7635a6de4ba0.json) |
| 2026-12-27T11:09:41Z | `7635a6de4b` | main | 28,541,777,350 | 1.834 | [json](history/2026-12-27-7635a6de4ba0.json) |
| 2026-12-26T11:01:07Z | `7635a6de4b` | main | 28,541,149,776 | 1.944 | [json](history/2026-12-26-7635a6de4ba0.json) |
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
