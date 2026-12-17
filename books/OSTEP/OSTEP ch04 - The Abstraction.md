---
tags:
  - os
source: "OSTEP ch. 4"
description: "What a process is, and how the OS virtualizes the CPU"
---
After completion, answer the following:
### 1. How does the OS provide the illusion to the user that it has more resources than it actually does?
the OS **virtualizes** the CPU using a the technique known as *[[time sharing]]*

### 2. What is time sharing
an OS scheduling technique that rapidly switches CPU time among multiple tasks

### 3. What is a process
the abstraction provided by the OS of a running program

### 4. Where is the currently executing instruction of the process stored?
in a process' physical (RAM) and virtual memory (address space)
### 5. What is a stack pointer?

### 6. What is a frame pointer

### 7. How does the instruction pointer, stack pointer, and frame pointer differ?


## Notes
a *process*  (running program) is one of the most fundamental abstractions that is provided to the users by the OS

the low-level machinery the OS requires for implementing virtualization of the CPU are *mechanisms*; low level methods or protocols that implement a needed piece of functionality. a **[[context switch]]** is an example of one of these mechanisms, giving the OS the ability to stop running one program and start running another on a given CPU

**space sharing** is the counterpart to our time sharing mechanisms, where a resource is divided (in space) among those using it
- disk space is naturally a space-shared resource; once a block is assigned to a file, it not assigned to another file unless the user deletes the original
the intelligence in the OS comes in the form of **policies**, which are algorithms for making some kind of decision within the OS
- a *scheduling policy* would be used by the OS to decide which program it should run given a number of any (likely by using historical information)
to understand a process, we have to understand it's **machine state**: what a program can read or update while it's running
memory is one component of a process' machine state. memory can be addressed by a process ([[address space]])
registers are also part of a process' machine state; where instructions can be explicitly read or update registers

## Connections
- [[OSTEP ch06 - Limited Direct Execution]]: how the OS runs a process and still keeps control
- [[process-management]]: the class-note version
