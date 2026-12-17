---
tags:
  - os
  - concurrency
source: "OSTEP ch. 26"
description: "Threads, per-thread stacks, race conditions and atomicity"
---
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

## Connections
- [[OSTEP ch27 - Thread API]]: creating and joining threads in code
- [[multithreaded-programming]]: threads from the class notes
- [[synchronization]]: critical sections from the class notes
