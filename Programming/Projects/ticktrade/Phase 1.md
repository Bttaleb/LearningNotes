---
tags:
  - ticktrade
  - os
  - phase-1
source: "OSTEP ch. 6 Limited Direct Execution"
rfc: "RFC-001 §1"
status: in-progress
---

# Phase 1: Limited Direct Execution

## The Crux
> How do we efficiently virtualize the CPU **with control**?

Virtualizing the CPU means the OS shares one physical CPU among many jobs: run one process for a little while, then another, and so on. This is [[time sharing]] the CPU.

Two challenges:
1. **Performance:** how do we virtualize without adding excessive overhead?
2. **Control:** how do we run processes efficiently while keeping control of the CPU?

Without control, a process could:
- run forever
- access information it shouldn't be allowed to access

So the central challenge is high performance *and* control at the same time.

---

## The Basic Technique: Direct Execution
*Direct* = just run the program directly on the CPU.

**Starting a program, with no limits:**

| OS | Program |
| --- | --- |
| Create entry for process list | |
| Allocate memory for program | |
| Load program into memory | |
| Set up stack with argc / argv | |
| Clear registers | |
| Execute **call** main() | |
| | Run main() |
| | Execute **return** from main |
| Free memory of process | |
| Remove from process list | |

This raises the two problems the rest of the chapter solves:
1. **Restricted operations:** how does the OS make sure the program doesn't do anything we don't want, while still running efficiently?
2. **Switching between processes:** while a process runs, the OS isn't running. How does the OS stop it and switch to another (implementing time sharing)?

---

## Problem 1: Restricted Operations
**Goal:** keep direct execution (running natively on the CPU) but stop the program from doing privileged things itself.

**Technique: protected control transfer.** The hardware provides different modes of execution:
- **Kernel mode:** the OS has access to the machine's full resources.
- **User mode:** applications don't have full access to hardware resources.

### How a program asks for a privileged operation
- **System call:** allow the kernel to carefully expose certain key pieces of functionality to user programs, such as accessing file system, creating & destroying processes, communicating with other processes, and allocating more memory
- **[[trap instruction]]:** an instruction needed to execute a system call. jumps into the kernel and raises privilege to kernel mode (system can now perform whatever privileged operations are needed).
- **Trap table** (set up at boot): How the kernel controls what code executes upon a trap
- **Kernel stack:** Where the processor pushes program counter, flags, and other registers
- **Return-from-trap:** Called by OS, returns into the calling user program, reducing the privilege level back to user mode

> Correction to my earlier side note: a system call *looks like* a normal procedure call (e.g. `open()`), but that's a C library wrapper. Inside it, the wrapper puts the system-call number and arguments where the kernel expects them, then executes the trap instruction. The hardware switches to kernel mode and jumps to the handler the OS registered in the trap table. The program never chooses a kernel address itself.

### Protocol timeline: system call (redraw from memory)

| OS @ boot (kernel) | Hardware                            | Program (user) |
| ------------------ | ----------------------------------- | -------------- |
| init trap table    | remember address of syscall handler |                |

| OS @ run (kernel)                                                                                                                                                                                 | Hardware                       | Program (user)                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ | --------------------------------------------------------- |
| 1. Create entry for process list<br>2. Allocate memory for program<br>3. Load program into memory<br>4. Setup user stack with argv<br>5. Fill kernel stack with reg/PC<br>6. **return-from-trap** |                                |                                                           |
|                                                                                                                                                                                                   |                                |                                                           |
|                                                                                                                                                                                                   |                                |                                                           |
|                                                                                                                                                                                                   |                                |                                                           |
|                                                                                                                                                                                                   |                                |                                                           |
|                                                                                                                                                                                                   | restore regs from kernel stack |                                                           |
|                                                                                                                                                                                                   | move to user mode              |                                                           |
|                                                                                                                                                                                                   | jump to main                   |                                                           |
|                                                                                                                                                                                                   |                                | Run main()<br>...<br>Call system call<br>**trap** into OS |
|                                                                                                                                                                                                   |                                |                                                           |

---

## Problem 2: Switching Between Processes
<!-- Fill in from the next sections of ch. 6 -->

### Cooperative approach
- How it works:
- Why it fails:

### Non-cooperative approach: timer interrupt
- How it works:
- Why it guarantees the OS gets control back:

### Context switch
- What gets saved, and where:
- Who saves it, hardware or OS:

### Protocol timeline: timer interrupt + context switch (redraw from memory)

| OS (kernel) | Hardware | Program (user) |
| --- | --- | --- |
| | | |

---

## Boxes

| Box | Input | Output | Promise |
| --- | --- | --- | --- |
| trap | | | |
| return-from-trap | | | |
| timer interrupt | | | |
| context switch | | | |

---

## Self-check (from memory)
- [ ] Why can't a program jump straight to a kernel address?
- [ ] Why must the trap table be set up at boot, in kernel mode?
- [ ] What breaks with the cooperative approach?
- [ ] Why is a system call slower than a normal function call?
- [ ] What does a context switch do to the CPU's caches?

---

## Measurements (ch. 6 homework)

| What | Machine | Result | Notes |
| --- | --- | --- | --- |
| System call cost | | | |
| Context switch cost | | | |

---

## Connections
- RFC-001 §1: a contended mutex's slow path makes a system call and can trigger a context switch. These costs explain why the hot path avoids locks.
- [[dual-mode]]: earlier class note on the mode bit
