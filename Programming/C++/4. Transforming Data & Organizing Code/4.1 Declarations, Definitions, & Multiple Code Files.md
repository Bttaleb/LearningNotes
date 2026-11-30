The following problem can arise from a simple program:
```cpp
#include <iostream>

int main() {
	std::cout << "Sum of 3 & 4 is: " << add(3,4) << '\n';
	return 0;
}

int add(int x, int y) {
	return x + y;
}
```

Expected: Sum of 3 & 4 is: 7
Instead:  'add': identifier not found

## Best Practices
### Option 1: Reorder function definitions
e.g. `int add(int x, int y)` before `int main()`

### Option 2: Use forward declaration
Allows us to tell the compiler about the *existence* of an identifier before actually defining it
Writing a function declaration statement is forward declaring
`int add(int x, int y);`
- func. decl. includes return type, name, parameters, and semicolon. No function body

Original program that didn't work, using a function declaration as a forward declaration
```cpp
#include <iostream>

int add(int x, int y);

int main() {
	std::cout << "Sum of 3 & 4 is: " << add(3,4) << '\n'; // now works because we forward declared add() above
	return 0;
}

int add(int x, int y) {
	return x + y;
}
```

## Initialization vs Instantiation

| Term                  | What Happens?                                            | Question answered        |
| --------------------- | -------------------------------------------------------- | ------------------------ |
| Instantiation         | an object is *created*; memory is reserved for it        | Does the object exist?   |
| Initialization        | the object gets its *first value*, at moment of creation | What does it start with? |
| Assignment (contrast) | an existing object gets a *new value*, later             | What does it hold now?   |

Code ex.
```cpp
int x{5};     // instantiation + initialization: x is created, & starts at 5
int y;        // instantiation only; y is created, with no value given -> garbage
y = 7;        // assignment: y already exists and gets a new value
```


### Instantiation can happen without initialization
- Insight: The safest code makes instantiation and initialization the same moment
`int x{};`
instead of
`int x;
## Declaration vs Definition
**Declarations** tell the compiler about the existence of an identifier and its type
**Definitions** are declarations that actually implements or instantiates the identifier

