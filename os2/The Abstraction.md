After completion, answer the following:
### 1. How does the OS provide the illusion to the user that it has more resources than it actually does?
the OS **virtualizes** the CPU using a the technique known as *time sharing*

### 2. What is time sharing
an OS scheduling technique that rapidly switches CPU time among multiple tasks

### 3. What is a process
the abstraction provided by the OS of a running program

### 4. Where is the currently executing instruction of the process stored?

### 5. What is a stack pointer?

### 6. What is a frame pointer

### 7. How does the instruction pointer, stack pointer, and frame pointer differ?


## Notes
a *process*  (running program) is one of the most fundamental abstractions that is provided to the users by the OS

the low level machinery the OS requires for implementing virtualization of the CPU are *mechanisms*; low level methods or protocols that implement a needed piece of functionality. a **context switch** is an example of one of these mechanisms, giving the OS the ability to stop running one program and start running another on a given CPU

**space sharing** is the counterpart to our time sharing mechanisms, where a resource is divided (in space) among those using it
- disk space is naturally a space-shared resource; once a block is assigned to a file, it not assigned to another file unless the user deletes the original