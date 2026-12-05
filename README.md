# Orin benchmark history

Written by `.github/workflows/bench.yml` (nightly and manual runs on `main`); one JSON file per run in [`history/`](history/), charts rendered by `tooling/benchmarks` (`bench-report render`, no external services). The same data as a stand-alone page: [`report.html`](report.html). Metrics and methodology: `docs/benchmarks.md` on `main`. Do not edit this branch by hand.

50 runs, 2026-10-14 to 2026-12-05. Latest: [`7635a6de4b`](https://github.com/HenrySchwerdt/orin/commit/7635a6de4ba00d5f68f1c6355860428eaad22201).

Instruction counts are the regression metric: they are deterministic for single-threaded programs, while wall time on a shared runner moves by 10-25 % between identical binaries.

![Orin to C wall-time ratio per benchmark over time](charts/ratio_wall.svg)

![Orin to C executed-instruction ratio per benchmark over time](charts/ratio_instructions.svg)

![Self-compile instructions and wall time over time](charts/selfcompile.svg)

![Parallel speedup by worker threads](charts/parallel.svg)

## Latest run


Commit `7635a6de4b` (main), 2026-12-05T13:11:26Z. Machine: INTEL(R) XEON(R) PLATINUM 8573C, 4 cores, 15.6 GiB, Linux-7.0.0-1020-azure-x86_64-with-glibc2.43. Runs per cell: 5 (median after one warm-up).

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
| appends | 0.008 (0.008-0.009) | 0.007 (0.007-0.007) | 0.004 (0.004-0.005) | 0.011 (0.010-0.011) | 0.072 (0.066-0.082) | 0.003 (0.003-0.004) |
| bintrees | 0.498 (0.498-0.501) | 0.478 (0.475-0.488) | 0.910 (0.906-0.913) | 1.188 (1.186-1.192) | 0.357 (0.354-0.364) | 1.046 (1.036-1.054) |
| bytesstr | 0.044 (0.043-0.044) | 0.039 (0.037-0.040) | 0.037 (0.036-0.037) | 0.009 (0.009-0.010) | 0.105 (0.103-0.118) | 0.032 (0.032-0.033) |
| fib | 0.302 (0.301-0.305) | 0.363 (0.363-0.364) | 0.164 (0.164-0.168) | 0.596 (0.594-0.597) | 0.550 (0.548-0.554) | 0.321 (0.320-0.322) |
| html | 0.155 (0.153-0.156) | 0.126 (0.124-0.126) | 0.142 (0.140-0.142) | 0.255 (0.249-0.262) | n/a | n/a |
| html_hand | 0.130 (0.130-0.131) | 0.096 (0.095-0.096) | n/a | n/a | n/a | n/a |
| http_parse | 0.115 (0.114-0.116) | 0.099 (0.098-0.102) | n/a | n/a | n/a | n/a |
| mapfreq | 0.140 (0.140-0.140) | 0.141 (0.141-0.142) | 0.068 (0.066-0.069) | 0.104 (0.103-0.107) | n/a | n/a |
| mutres | 0.135 (0.134-0.138) | 0.115 (0.114-0.115) | 0.033 (0.032-0.034) | 0.077 (0.077-0.078) | 0.086 (0.085-0.086) | 0.029 (0.029-0.031) |
| nbody | 0.052 (0.051-0.052) | 0.060 (0.059-0.060) | 0.062 (0.062-0.063) | 0.091 (0.091-0.092) | n/a | n/a |
| pqueue | 0.157 (0.155-0.159) | 0.115 (0.113-0.119) | 0.080 (0.080-0.080) | 0.191 (0.189-0.193) | 0.256 (0.253-0.270) | 0.089 (0.088-0.090) |
| qsort_func | 0.231 (0.230-0.231) | 0.236 (0.234-0.238) | 0.201 (0.201-0.203) | 0.397 (0.391-0.409) | n/a | n/a |
| qsort_inplace | 0.127 (0.126-0.127) | 0.124 (0.123-0.125) | 0.099 (0.099-0.100) | 0.112 (0.112-0.113) | n/a | n/a |
| sieve | 0.169 (0.167-0.174) | 0.179 (0.170-0.183) | 0.140 (0.136-0.151) | 0.308 (0.283-0.329) | 0.208 (0.207-0.220) | 0.169 (0.153-0.176) |
| sortedmap | 0.246 (0.244-0.247) | 0.259 (0.258-0.260) | n/a | n/a | n/a | n/a |
| streams | 0.145 (0.143-0.149) | 0.120 (0.119-0.123) | n/a | n/a | n/a | n/a |
| strings | 0.069 (0.069-0.070) | 0.068 (0.067-0.098) | 0.066 (0.065-0.066) | 0.065 (0.057-0.066) | 0.241 (0.235-0.247) | 0.030 (0.030-0.031) |
| tasks | 4.481 (4.102-4.741) | 4.528 (4.359-4.749) | n/a | n/a | n/a | n/a |
| url | 0.366 (0.362-0.372) | 0.365 (0.364-0.367) | n/a | n/a | n/a | n/a |
| wordfreq | 0.111 (0.111-0.111) | 0.110 (0.110-0.110) | 0.101 (0.100-0.101) | 0.116 (0.115-0.118) | n/a | n/a |

### Ratio to C (wall-time median; lower is better, 1.00x = as fast as C)

| benchmark | Orin C/C | Orin LLVM/C | Go/C | Java/C | Rust/C |
|---|---:|---:|---:|---:|---:|
| appends | 1.84x | 1.54x | 2.42x | 16.28x | 0.79x |
| bintrees | 0.55x | 0.53x | 1.30x | 0.39x | 1.15x |
| bytesstr | 1.19x | 1.07x | 0.25x | 2.84x | 0.88x |
| fib | 1.84x | 2.22x | 3.63x | 3.35x | 1.96x |
| html | 1.09x | 0.89x | 1.80x | n/a | n/a |
| html_hand | n/a | n/a | n/a | n/a | n/a |
| http_parse | n/a | n/a | n/a | n/a | n/a |
| mapfreq | 2.06x | 2.08x | 1.54x | n/a | n/a |
| mutres | 4.16x | 3.54x | 2.37x | 2.63x | 0.90x |
| nbody | 0.83x | 0.97x | 1.47x | n/a | n/a |
| pqueue | 1.97x | 1.44x | 2.39x | 3.20x | 1.11x |
| qsort_func | 1.15x | 1.17x | 1.97x | n/a | n/a |
| qsort_inplace | 1.28x | 1.25x | 1.13x | n/a | n/a |
| sieve | 1.21x | 1.28x | 2.20x | 1.48x | 1.20x |
| sortedmap | n/a | n/a | n/a | n/a | n/a |
| streams | n/a | n/a | n/a | n/a | n/a |
| strings | 1.05x | 1.03x | 0.99x | 3.67x | 0.45x |
| tasks | n/a | n/a | n/a | n/a | n/a |
| url | n/a | n/a | n/a | n/a | n/a |
| wordfreq | 1.10x | 1.09x | 1.15x | n/a | n/a |

### CPU time (user + sys, median s) and peak RSS (MiB)

| benchmark | orin CPU | llvm CPU | c CPU | go CPU | java CPU | rust CPU | orin RSS | llvm RSS | c RSS | go RSS | java RSS | rust RSS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| appends | 0.008 | 0.006 | 0.004 | 0.014 | 0.117 | 0.003 | 4.8 | 4.9 | 4.8 | 8.1 | 48.5 | 5.2 |
| bintrees | 0.498 | 0.478 | 0.910 | 2.608 | 0.415 | 1.046 | 17.6 | 17.8 | 9.6 | 12.9 | 301.2 | 10.0 |
| bytesstr | 0.043 | 0.039 | 0.036 | 0.013 | 0.130 | 0.032 | 11.6 | 11.9 | 11.6 | 6.1 | 104.8 | 5.1 |
| fib | 0.302 | 0.363 | 0.163 | 0.596 | 0.566 | 0.321 | 1.6 | 1.8 | 1.5 | 1.7 | 38.8 | 2.2 |
| html | 0.154 | 0.125 | 0.141 | 0.334 | n/a | n/a | 3.9 | 4.1 | 2.1 | 7.9 | n/a | n/a |
| html_hand | 0.130 | 0.095 | n/a | n/a | n/a | n/a | 2.7 | 2.9 | n/a | n/a | n/a | n/a |
| http_parse | 0.114 | 0.098 | n/a | n/a | n/a | n/a | 1.8 | 1.9 | n/a | n/a | n/a | n/a |
| mapfreq | 0.139 | 0.141 | 0.067 | 0.121 | n/a | n/a | 11.2 | 11.4 | 5.0 | 7.1 | n/a | n/a |
| mutres | 0.135 | 0.115 | 0.032 | 0.077 | 0.122 | 0.029 | 1.7 | 1.8 | 1.5 | 1.8 | 39.3 | 2.0 |
| nbody | 0.051 | 0.059 | 0.062 | 0.091 | n/a | n/a | 1.9 | 1.8 | 1.8 | 1.6 | n/a | n/a |
| pqueue | 0.157 | 0.114 | 0.079 | 0.198 | 0.334 | 0.088 | 6.3 | 6.5 | 4.8 | 14.8 | 62.2 | 5.2 |
| qsort_func | 0.230 | 0.235 | 0.201 | 0.476 | n/a | n/a | 36.4 | 36.6 | 22.0 | 37.9 | n/a | n/a |
| qsort_inplace | 0.127 | 0.124 | 0.099 | 0.126 | n/a | n/a | 17.0 | 17.1 | 16.8 | 24.4 | n/a | n/a |
| sieve | 0.169 | 0.178 | 0.140 | 0.458 | 0.238 | 0.168 | 77.9 | 78.2 | 77.7 | 231.8 | 116.3 | 78.4 |
| sortedmap | 0.246 | 0.258 | n/a | n/a | n/a | n/a | 11.2 | 11.4 | n/a | n/a | n/a | n/a |
| streams | 0.145 | 0.119 | n/a | n/a | n/a | n/a | 39.9 | 40.1 | n/a | n/a | n/a | n/a |
| strings | 0.068 | 0.067 | 0.065 | 0.079 | 0.503 | 0.029 | 46.3 | 46.5 | 34.8 | 23.5 | 138.9 | 20.1 |
| tasks | 4.466 | 4.469 | n/a | n/a | n/a | n/a | 14.1 | 14.4 | n/a | n/a | n/a | n/a |
| url | 0.365 | 0.364 | n/a | n/a | n/a | n/a | 6.5 | 6.7 | n/a | n/a | n/a | n/a |
| wordfreq | 0.111 | 0.109 | 0.100 | 0.118 | n/a | n/a | 2.3 | 2.5 | 1.9 | 6.5 | n/a | n/a |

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
| parallel_collatz | 1 | 0.699 (0.697-0.700) | 0.698 | 1.00x | 100 % | 1.00x | same |
| parallel_collatz | 2 | 0.395 (0.393-0.398) | 0.729 | 1.77x | 89 % | 1.04x | same |
| parallel_collatz | 4 | 0.273 (0.273-0.275) | 0.963 | 2.56x | 64 % | 1.38x | same |
| streams_parallel | 1 | 0.753 (0.750-0.757) | 0.752 | 1.00x | 100 % | 1.00x | same |
| streams_parallel | 2 | 0.390 (0.389-0.390) | 0.756 | 1.93x | 97 % | 1.01x | same |
| streams_parallel | 4 | 0.283 (0.282-0.285) | 1.060 | 2.66x | 66 % | 1.41x | same |

Speedup = wall(1 thread) / wall(n); efficiency = speedup / n. CPU time that grows with n is overhead or oversubscription (more threads than free cores).

### Self-compile (orin2 compiles compiler/main.or)

| wall s (min-max) | CPU s | peak RSS MiB | instructions | output identical to stage2.c |
|---:|---:|---:|---:|---|
| 2.340 (2.323-2.397) | 4.076 | 395.0 | 28,542,554,906 | yes |


## All runs

| date | commit | ref | self-compile instructions | self-compile wall s | file |
|---|---|---|---:|---:|---|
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
