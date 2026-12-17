---
tags:
  - security
  - architecture
source: "OS Class (Jan 2026), OSTEP ch. 6"
description: "How a user program asks the OS kernel for a service"
---
# System Calls

The interface between a running program and the OS
- allows user programs to request services from the OS [[kernel]], such as opening files, creating processes and allocating memory

## How it works
1. The program calls an API function such as `open()`. It looks like a normal function, but it's a library wrapper
2. The wrapper puts the system call number and arguments where the kernel expects them
3. It executes a [[trap instruction]], which switches from user mode to kernel mode ([[dual-mode]])
4. The kernel looks up the number in the system call table and runs the matching function
5. Return-from-trap switches back to user mode with the result

## Connections
- [[chapter-2-review]]: the 8-step exam version, and the ways to pass parameters
- [[OSTEP ch06 - Limited Direct Execution]]: the full timeline, including the trap table
