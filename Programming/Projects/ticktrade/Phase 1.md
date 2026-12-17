---
tags:
  - ticktrade
  - os
  - phase-1
source: OSTEP ch. 6 homework (Measurement)
rfc: RFC-001 §1
status: in-progress
---

# OSTEP ch. 6 (LDE)
### The Crux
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

### Limited Direct Execution (LDE) Protocol timeline: system call 

| OS @ boot (kernel)  | Hardware                                     | Program (user) |
| ------------------- | -------------------------------------------- | -------------- |
| **init trap table** | remember address of...<br>   syscall handler |                |

| OS @ run (kernel)                                                                                                                                                                                 | Hardware                                                                     | Program (user)                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | --------------------------------------------------------- |
| 1. Create entry for process list<br>2. Allocate memory for program<br>3. Load program into memory<br>4. Setup user stack with argv<br>5. Fill kernel stack with reg/PC<br>6. **return-from-trap** |                                                                              |                                                           |
|                                                                                                                                                                                                   | restore regs from kernel stack<br>move to user mode<br>jump to main          |                                                           |
|                                                                                                                                                                                                   |                                                                              | Run main()<br>...<br>Call system call<br>**trap** into OS |
|                                                                                                                                                                                                   | save regs to kernel stack<br>move to kernel mode<br>jump to trap handler     |                                                           |
| Handle trap<br>Do work of syscall<br>**return-from-trap**<br>                                                                                                                                     |                                                                              |                                                           |
|                                                                                                                                                                                                   | restore regs from kernel stack<br>move to user mode<br>jump to PC after trap |                                                           |
|                                                                                                                                                                                                   |                                                                              | ...<br>return from main<br>**trap** (via `exit()`)        |
| Free memory of process<br>Remove from process list                                                                                                                                                |                                                                              |                                                           |
The 2 phases in the LDE protocol are as follows
1. *Boot time*
	kernel initializes trap table & CPU remembers its location for subsequent use via privileged instructions (highlighted in bold)
2. *Running a process*
	- kernel sets up a few things before using a **return-from-trap** instruction to start 
	- when process wishes to issue syscall, it traps back into OS (which handles it and returns via **return-to-trap**)
	- process completes work and returns from `main()`

---

## Problem 2: Switching Between Processes
How can the OS **regain control** of the CPU so that it can switch between processes?

### Cooperative approach
- How it works: OS *trusts* the processes of the system to behave reasonably. The processes makes **syscalls** to transfer control of CPU to the OS
- Why it fails: Processes can get stuck in an infinite loop, requiring us to **reboot the machine**

### Non-cooperative approach: timer interrupt
- How it works: a timer device is programmed to raise an interrupt every so many milliseconds
- Why it guarantees the OS gets control back: When interrupts are raised, current running process is halted, and pre-configured **interrupt-handler** in the OS runs (OS can now stop current process and start a different one)

### Context switch
- What gets saved, and where: a few register values for the currently-executing process onto its kernel stack
- Who saves it, hardware or OS: The OS, by doing so, ensures when **return-from-trap** instruction is executed, the system resumes execution of another process instead of returning to the same one

### Protocol timeline: timer interrupt + context switch (redraw from memory)

| OS @ boot (kernel)        | Hardware                                                         | Program (user) |
| ------------------------- | ---------------------------------------------------------------- | -------------- |
| **initialize trap table** |                                                                  |                |
|                           | remember address of...<br>   syscall handler<br>   timer handler |                |
| **start interrupt timer** |                                                                  |                |
|                           | start timer<br>interrupt CPU in x ms                             |                |

| OS @ run (kernel)                                                                                                                                                                 | Hardware                                                                                         | Program (user)   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ---------------- |
|                                                                                                                                                                                   |                                                                                                  | Process A<br>... |
|                                                                                                                                                                                   | **timer interrupt**<br>save regs(A) to k-stack(A)<br>move to kernel mode<br>jump to trap handler |                  |
| Handle trap<br>Call `switch()` routine<br>   save regs(A) to proc-struct(A)<br>   restore regs(B) from proc-struct(B)<br>   switch to k-stack(B)<br>**return-from-trap (into B)** |                                                                                                  |                  |
|                                                                                                                                                                                   | restore regs(B) from k-stack(B)<br>move to user mode<br>jump to B's PC                           |                  |
|                                                                                                                                                                                   |                                                                                                  | Process B<br>... |
Process A is running and then is interrupted by the **timer interrupt**
Hardware saves its registers (onto kernel stack) and enters the kernel (switch to kernel mode)
In timer interrupt handler, OS decides to switch from running Process A to Process B
	at this point, calls `switch()` routine (saves registers of Process A, restores Process B's) and **switches contexts**, specifically by changing the stack pinter to use B's kernel stack
Finally, OS **returns-from-trap** (restores B's registers and starts running it)

---
## Self-check (from memory)
- [ ] Why can't a program jump straight to a kernel address?
- [ ] Why must the trap table be set up at boot, in kernel mode?
- [ ] What breaks with the cooperative approach?
- [ ] Why is a system call slower than a normal function call?
- [ ] What does a context switch do to the CPU's caches?

---
## Connections
- RFC-001 §1: a contended mutex's slow path makes a system call and can trigger a context switch. These costs explain why the hot path avoids locks.
- [[dual-mode]]: earlier class note on the mode bit

# OSTEP ch. 26 Concurrency
We have an abstraction for a single running process: a **thread** (single point of execution)
We can use a **multi-threaded** program which has more than one point of execution (multiple PCs)
- if two threads are running on a single processor, switching from one (T1) to running the other (T2), a **[[context switch]]** takes place (similar to the context switch between processes)
>Why is this the case?
>- register state of T1 must be saved and the register state of T2 restored before running T2

With processes, we saved state to a **Process Control Block (PCB)**
Now, we'll need one or more **Thread Control Blocks (TCBs)** to store a thread's state within a process

*One major difference* in the **context switch** we perform between **threads** as compared to processes:
> [[address space]] remains the same (no need to switch which page table we are using)

The way the **stack** behaves is another difference between a thread and a process (we will refer to a classic process as a **single-threaded** process)

In a multi-threaded process, threads run independently. Instead of a single stack in the address space, there will be one per thread. The stack of the relevant thread can be called the **thread-local** storage

### Example: Thread Creation
> We want to run a program that created two threads, each doing independent work (printing "A" or "B")

The main program created two threads, running the function `myThread()`, with different arguments (string A or B)
- Once created, threads can start running right away
After creating two threads (T1 & T2), main thread calls `pthread_join()`, which waits for the particular thread to complete

In the program `thread.cpp`, the ordering of execution is not particularly the same every time (although our code stays the same)
#### Thread Trace (1)

| main                                                                                          | Thread 1                      | Thread 2                      |
| --------------------------------------------------------------------------------------------- | ----------------------------- | ----------------------------- |
| start running<br>prints "main: begin"<br>creates Thread 1<br>creates Thread 2<br>waits for T1 |                               |                               |
|                                                                                               | runs<br>prints "A"<br>returns |                               |
| waits for T2                                                                                  |                               |                               |
|                                                                                               |                               | runs<br>prints "B"<br>returns |
| prints "main: end"                                                                            |                               |                               |
#### Thread Trace (2)

| main                                                                                                                               | Thread 1                      | Thread 2                      |
| ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- | ----------------------------- |
| starts running<br>prints "main: begin"<br>creates Thread 1                                                                         |                               |                               |
|                                                                                                                                    | runs<br>prints "A"<br>returns |                               |
| creates Thread 2                                                                                                                   |                               |                               |
|                                                                                                                                    |                               | runs<br>prints "B"<br>returns |
| waits for T1<br>   *returns immediately; T1 is done*<br>waits for T2<br>   *returns immediately; T2 is done*<br>prints "main: end" |                               |                               |#
#### Thread Trace (3)

| main                                                                           | Thread 1                      | Thread 2                      |
| ------------------------------------------------------------------------------ | ----------------------------- | ----------------------------- |
| starts running<br>prints "main: begin"<br>creates Thread 1<br>creates Thread 2 |                               |                               |
|                                                                                |                               | runs<br>prints "B"<br>returns |
| waits for T1                                                                   |                               |                               |
|                                                                                | runs<br>prints "A"<br>returns |                               |
| waits for T2<br>   *returns immediately; T2 is done<br>prints "main: end"<br>  |                               |                               |

### It gets worse; shared data (why counter++ breaks with two threads)
Why does a multi-threaded process break a global shared variable?

A `counter++` instruction is 1 line of code; but it's really 3 instructions
	1. load the contents of `counter`'s address into register of T1
	2. add 1 to the contents of T1's registers
	3. store the contents of T1's register back into the address of `counter`
Our `counter`'s address is shared amongst both threads (T1 & T2), whereas T1 and T2's registers are private
Since the scheduling of our threads are *uncontrolled*, the OS may interrupt at the wrong moment (after adding), giving T2 old data to work with;
Thus, T2 sees `counter`'s old value 50, adds 1, and writes 51 to the address of `counter`; T1 then comes back and stores 51 to our counter's address again, giving us a final total of 51 instead of 52.
This is known as a **[[race condition]]**; the code is a **critical section**; what we want is **mutual exclusion**
> Due to race conditions, we get **indeterminate** results (different result each time)

**Self-check**: If the interrupt landed after T1's store instead, would the final value be wrong?
> No because after T2's state is restored, it would operate on our new `counter`'s value (51); giving us a total of 52

## Atomicity
### The Crux
> Provides support for synchronization

How can we remove the possibility of an untimely interrupt?
> Through this "super instruction" that allows the hardware to guarantee we execute **atomically**
> - In this context, it means "as a unit" or "all or none"

**Atomic** operations make it appear as if all the actions we want to group together occurred, or that none of them occurred with no in-between state visible (a **transaction**)

We can build a set of **synchronization primitives** (by asking the hardware for a few useful instructions), which allow us to build multi-threaded code that accesses the *critical section* in a synchronized and controlled manner

# OSTEP ch. 27 Interlude: Thread API
### The Crux
> Creating and controlling threads
#### Thread Creation
```cpp
#include <thread>
int
pthread_create(     pthread_t *          thread,
              const pthread_attr_t *     attr,
                    void *              (start_routine)(void),
                    void *               arg);
```
There are 4 arguments:
1. `thread` -> a pointer to a struct. of type `pthread_t` (used to interact with this thread)
2. `attr` -> specify any attributes the thread might have (setting stack size or info. about scheduling priority)
3. `start_routine` -> "which function should this thread start running in?" (passed a single arg. of type `void`, and returns a void pointer)
4. `arg` -> argument to be passed to the function where thread begins execution
```cpp
// require an int argument instead of void pointer
int pthread_create(..., // first two args are the same
                    void *              (start_routine)(int),
                    int                  arg);
// took a void pointer as argument, but returned an int
int pthread_create(..., // first two args are the same
                    int                 (start_routine)(void),
                    void *               arg);
```
#### Thread Completion
If we wanted to wait for a thread to complete, call the routine `pthread_join()`
```cpp
int pthread_join(pthread_t thread, void **value_ptr);
```
This routine takes 2 arguments:
1. of type `pthread_t`, used to specify which thread to wait for
2. a pointer to the return value you expect back