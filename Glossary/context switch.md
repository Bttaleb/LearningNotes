---
type: definition
aliases:
  - context switches
  - context switching
source: "OSTEP ch. 6, OS Class"
description: "The OS saves one process or thread's state and restores another's, so the CPU continues with the other one"
---
# context switch

**In one line:** the OS saves the running process's (or thread's) CPU state and restores another's, so the CPU carries on with the other one.

## What it means
- **Saved and restored:** registers, including the program counter and stack pointer
- **Why it costs:** the switch itself does no useful work, and the next process may find little of its data in the cache or TLB
- **Process vs. thread:** switching between threads of the same process keeps the same [[address space]], so it's cheaper
- **Not the same as a mode switch:** a system call enters the [[kernel]] through a [[trap instruction]] and can return to the *same* process. No context switch is required.

## Example
The timer interrupts Process A. The OS runs `switch()`: save A's registers, restore B's, move to B's kernel stack, then return-from-trap into B. Full timeline in [[OSTEP ch06 - Limited Direct Execution]].

It's the mechanism that makes [[time sharing]] possible.
