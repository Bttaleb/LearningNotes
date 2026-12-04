---
type: definition
aliases: []
source: ""
description: ""
---
_OSTEP_ ch. 6 (Limited Direct Execution): what a system call and a context switch are.

Virtualization of CPU requires the OS to share thee physical CPU among many jobs
How do we do this?
- run one process for a little while, then run another, and so forth
- this is called **time sharing** the CPU
Comes with challenges:
1. performance -> how to implement virtualization without adding excessive overhead?
2. control -> how to run processes efficiently while retaining control over the CPU?
Control is important, what can happen without it?
	- processes can run forever
	- processes can access information that it shouldn't be allowed to access
Our central challenge becomes obtaining high performance while maintaining control when building an operating system

### We want to efficiently virtualize the CPU with control

## Basic technique: Limited Direct Execution
*Direct* comes from the simple idea: just run the program directly on the CPU
**when the OS wishes a program to start running** (without limits):

| OS                            | Program                    |
| ----------------------------- | -------------------------- |
| Create entry for process list |                            |
| Allocate memory for program   |                            |
| Load program into memory      |                            |
| Set up stack with argc / argv |                            |
| Clear registers               |                            |
| Execute **call** main()       |                            |
|                               | run main()                 |
|                               | execute *return* from main |
| free memory of process        |                            |
| remove from process list      |                            |
The problem with this simple approach might be:
1. if we run a program, how can the OS make sure the program doesn't do anything we don't want it to do, while running efficiently?
2. when running a process, how does the OS stop it from running and switch to another process (implementing **time sharing**)

## Handling Problem 1
Goal: Direct Execution, requires running programs natively on hardware CPU
What if the process wishes to perform a restricted operation (issuing I/O request to disk, gaining access to more system resources)
**We need to be able to perform restricted operations**, without giving the process complete control over the system (OS & hardware need to work together)

## Side notes
How does the OS know that the call is a system call?
a *procedure* call had a hidden [[trap instruction]] within

