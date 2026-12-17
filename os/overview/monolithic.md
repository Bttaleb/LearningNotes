## Monolithic kernel (what the OS notes mean)
The whole OS (scheduling, memory management, file systems, drivers) runs as one program in [[kernel]] mode, sharing one [[address space]]
- **Pro:** fast, since parts of the OS call each other directly
- **Con:** no isolation, so a bug in one part can crash the whole system

Trade-offs against layered and microkernel designs: [[chapter-2-review]]

## Monolithic application (same word, different level)
type of software architecture where functional components (UI, business logic, data access) are interconnected and bundled into a <mark style="background:rgba(5, 117, 197, 0.2)">single unified codebase</mark>