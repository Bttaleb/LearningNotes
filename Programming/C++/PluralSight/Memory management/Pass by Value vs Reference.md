## Passing Parameters by Value
> Function operators on *copies*!!!

```cpp
// a and b are distinct variables from x and y (compiler copies x onto a)
void doSomething(int a, int b) {
... // modifying local copies
}
doSomething(x, y) // call site
```

When parameters are passed by value `int a, int b`, a and b get *copies* or *duplicates* of the original values specified at the call site
- thus, all modifications made to `a` and `b` are **NOT** reflected to original variables `x` and `y`

##