How items are inserted or removed, stack and queues exhibit opposite behaviors

### Stack under the hood
Stacks are initialized by created a fixed-size array
We keep track of current **top** element using an integer index in the array (or stack pointer)
Trying to push another element while our stack is full will cause a stack overflow

We can use a linked-list of fixed size arrays where our underlying data structure grows to make room for new elements
### Stack Implementation in C++ STL `std::stack<T>`
Stack and LIFO (Last in, First out)
`std::stack<T>` -> type is specified in angle brackets
`stack::push`, to push to top of stack
`stack::pop`, to pop top of stack
`stack::top` peeks at the top element
`stack::size` returns number of elements

### Queue Implementation in C++ STL `std::queue<T>`
Queues and FIFO (First in, First Out)
- The first person (first in ) in line will be the first to be served (first out)
Practical Example: Printing Queue
1. user A sends doc
2. user B sends doc
3. user C sends doc
Printer prints one doc at a time A->B->C

Queue Operations also include a `push` and `pop` where:
`queue::push` -> adds to the end of the queue
`queue::pop` -> takes off the front of the queue
`queue::back` -> accesses the element at the back or end of the queue
```
[  back  |  x  |  y  |  z  | front ]
```
`queue::front` -> accesses the element at the front or beginning of the queue
`queue::size` -> get the number of elements stored in the queue