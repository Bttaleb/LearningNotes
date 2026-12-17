---
type: definition
aliases:
  - address spaces
source: "OSTEP ch. 4, OS Class"
description: "The set of memory addresses a process can use: its own private view of memory"
---
# address space

**In one line:** the memory addresses a process can use, which is its own private view of memory.

## What it means
- Holds the program's code, data, heap and stack
- The addresses are **virtual**. The page table maps them to physical memory ([[chapter-8-main-memory]])
- **Processes** each get their own, which is why they need IPC to share data ([[ipc-models]])
- **Threads** in one process share it. Each thread still gets its own stack inside it ([[multithreaded-programming]])

## Example
Two processes can both use address `0x3A7F` and reach different physical memory, because each has its own page table.
