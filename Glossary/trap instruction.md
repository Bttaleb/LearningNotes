---
type: definition
aliases: []
source: ""
description: ""
---
## define
a processor instruction (or hardware-triggered event) that forces the CPU to switch from  *unprivileged* user mode to *privileged* [[kernel]] mode so OS can safely run protected code or handle an event

## *when* traps happen
system calls
program exceptions/faults
debugging/breakpoints

## *what* happens during a trap
**save state** -> CPU saves execution state onto a *trap frame* on kernel stack for later use
**switch privilege & look up handler** -> CPU elevates privilege to kernel mode and uses *dispatch table* - such as the *Interrupt Descriptor Table (DIT)* on x86 - to find the right trap handler address
**run kernel handler** -> OS inspects trap or system all number, runs the requested 
