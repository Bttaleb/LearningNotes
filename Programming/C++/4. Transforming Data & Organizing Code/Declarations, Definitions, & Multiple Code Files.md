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

## Initialization vs Instatiation

## Declaration vs Definition
**Declarations** tell the compiler about the existence of an identifier and its type
**Definitions** are declarations that actually implements or instantiates the identifier

