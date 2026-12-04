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