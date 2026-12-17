---
type: definition
aliases:
  - time-sharing
  - timesharing
source: "OSTEP ch. 4 and 6, OS Class"
description: "Sharing one CPU by running each process for a short slice, then switching to the next"
---
# time sharing

**In one line:** share one CPU among many processes by running each for a short time, then switching to the next.

## What it means
- Gives each process the illusion of having its own CPU (virtualizing the CPU)
- Each turn ends in a [[context switch]], so very short slices waste time on switching
- **vs. multiprogramming:** multiprogramming switches when a job waits for I/O, to keep the CPU busy. Time sharing also switches on a timer, to keep response time low. See [[execution-models]].
- **vs. space sharing:** space sharing divides the resource itself, like disk blocks, instead of taking turns

## Example
Round Robin gives every process a fixed time quantum and rotates through the ready queue ([[chapter-6-cpu-scheduling]]).
