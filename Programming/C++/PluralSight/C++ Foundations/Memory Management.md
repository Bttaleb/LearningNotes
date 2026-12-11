## Pointers
```cpp
int i = 0;
// a reference MUST be initialized when declared and it can't be rebound to refer to something else later
int& ri = i; 
// ri is an integer reference(&) to i. two names for the same piece of memory: ri, i = 0
ri++; // increments the reference to i: i, ri = 1

int* pi = &i; // pi holds the address of i: *pi = 1
// to use a pointer, we want to dereference it to extract the value
// initialize an integer k, and instantiate it to the value of pi(1)
int k = *pi; // i, ri, pi, k = 1

*pi = 7; // put 7 into the address that pi points to: i, ri, pi = 7 | k = 1;
// remember pi points to i, ri references i, and k was set to pi's old value (1)
(*pi)++; // increment the value of pi: i, ri, pi = 8 | k = 1;

int j = 2
pi = &j; // assign the address of j to pi, no longer points to i: pi = 2

pi = nullptr; // pi points to nothing;
if (pi) { // doesn't run
	(*pi)++; 
}

```

### std::optional
- ideal for single item that may or may not exist
- has member functions including `has_value()` and `value()`
- has operator overloads for `*` and `->`, and Boolean conversion
### std::string
- keeps the characters on the free store, manages them for you
### std::vector
- keeps the elements of the vector on the free store, manages them for you
### std::expected
- holds one of two possibilities (not on the free store)
- "heres your answer or heres an error object explaining why you don't have an answer"