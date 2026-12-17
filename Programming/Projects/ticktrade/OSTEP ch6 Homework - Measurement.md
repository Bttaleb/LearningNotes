---
tags:
  - ticktrade
  - os
  - phase-1
  - measurement
source: "OSTEP ch. 6 homework (Measurement)"
status: in-progress
---

# OSTEP ch. 6 Homework: Measuring System Calls and Context Switches

## Goal
Put real numbers on the two costs from [[OSTEP ch06 - Limited Direct Execution]]: entering the kernel (system call) and switching processes ([[context switch]]). These are the costs behind a contended mutex, and why ticktrade's hot path avoids locks (RFC-001 §1).

## The three parts
1. **Timer precision:** how small an interval can my clock actually measure?
2. **System call cost:** time many cheap calls (`read(fd, buf, 0)`) and divide.
3. **Context switch cost:** two processes ping-pong 1 byte over two pipes, pinned to the same CPU (Linux only: `sched_setaffinity` / `taskset`). Subtract the system-call cost, divide by the number of switches.

## Part 1 results (MacBook Air, Apple Silicon)
- Back-to-back `steady_clock::now()` gaps are only ever **0, 41 or 42 ns**.
- **Resolution ≈ 41.67 ns** (one tick of a 24 MHz counter). Every measurement is a multiple of it.
- A gap of 0 = both reads in the same tick, so one `now()` call costs **less than one tick**.
- Cost per `now()` (1M calls ÷ 1M): ___ ns

## Takeaways
- **You can't time one fast event.** Time many and divide. Rounding error is up to one tick, so keep the measured total ≥ 100 ticks (~4.2 µs) for <1% error; use far more iterations to beat OS noise.
- **Distributions, not single numbers.** Store every sample, sort, report min / median / p99 / max. The max shows when the OS interrupted.
- **Benchmark with `-O2`, and use every result.** Otherwise the compiler can delete the work you're timing (unused `total`).
- **Debuggers distort timing (observer effect).** Pausing between two clock reads measured my reaction time, not the code. Debug logic, never measure under a debugger.
- **Some "system calls" never enter the kernel.** On Linux, `gettimeofday` / `clock_gettime` usually run in user space (vDSO), so don't use them as the call you measure.
- **Pinning matters.** A context-switch test across two CPUs measures something different from one CPU stopping one process and starting another.

## Parts 2 & 3 (to do)
| What | Prediction | Result | Why the gap |
| --- | --- | --- | --- |
| System call (`read`, 0 bytes) | | | |
| Context switch, pinned | | | |
| Context switch, unpinned | | | |

## Connections
- [[OSTEP ch06 - Limited Direct Execution]]: trap / return-from-trap and context switch mechanics
- RFC-001 §1 and §10 (benchmark plan): these measurement habits carry straight into the queue benchmarks
