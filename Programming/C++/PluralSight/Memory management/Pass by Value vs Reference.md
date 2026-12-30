## Passing Parameters by Value
> Function operators on *copies*!!!

```cpp
// a and b are distinct variables from x and y (compiler copies x onto a)
void doSomething(int a, int b) {
... // modifying local copies
}
doSomething(x, y) // call site
```

By **Value**: `int a`,  `int b`
> `a` and `b` get *copies* or *duplicates* of the original values specified at the call site
- all modifications made to `a` and `b` are **NOT** reflected to original variables `x` and `y`

## Passing Parameters by Reference
> Function operates on *original* variables
```cpp
// `a` refers to original value `x`, `b` refers to original value `y` (no copies!)
void doSomething(int& a, int& b) {
...
}
doSomething(x, y); // can change the values of x and y
```

By **Reference**: `int& a`, `int& b`
> Gives function *write* access to the original variables at the call site
- no copies are made, function modifies original variables passed to it
