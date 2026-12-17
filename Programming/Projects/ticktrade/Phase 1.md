---
tags:
  - ticktrade
  - os
  - phase-1
source: OSTEP ch. 4, 6, 26, 27
rfc: RFC-001 §1
status: in-progress
---

# Phase 1: OS foundations for ticktrade

## Reading notes
- [[OSTEP ch04 - The Abstraction]]
- [[OSTEP ch06 - Limited Direct Execution]]
- [[OSTEP ch26 - Concurrency]]
- [[OSTEP ch27 - Thread API]]

## Homework
- [[OSTEP ch6 Homework - Measurement]]: timer precision, system call cost, context switch cost

## What applies to ticktrade
- RFC-001 §1: a contended mutex's slow path makes a system call and can trigger a context switch. These costs explain why the hot path avoids locks.
