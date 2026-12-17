---
type: definition
aliases:
  - race conditions
source: "OSTEP ch. 26, OS Class"
description: "The result depends on the timing of threads or processes that access shared data"
---
# race condition

**In one line:** the result depends on the order in which threads or processes happen to run while accessing shared data.

## What it means
- Needs shared data, at least one writer, and no coordination between them
- Results are **indeterminate**: the same program can be right on one run and wrong on the next
- The code that touches the shared data is the **critical section**. The fix is **mutual exclusion**: one thread in it at a time ([[synchronization]], [[synchronization-tools]])

## Example
`counter++` is really three steps: load, add, store. With `counter = 50`:
1. T1 loads 50, adds 1, and is interrupted before storing
2. T2 loads 50, adds 1, stores 51
3. T1 resumes and stores 51

Two increments, but the result is 51 instead of 52. Full walkthrough in [[OSTEP ch26 - Concurrency]].
