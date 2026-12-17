---
tags:
  - os
  - concurrency
source: "OSTEP ch. 27"
description: "Creating threads and waiting for them with pthreads"
---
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

## Connections
- [[OSTEP ch26 - Concurrency]]: why threads need coordination
