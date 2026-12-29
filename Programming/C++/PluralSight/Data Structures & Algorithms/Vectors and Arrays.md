Vectors guarantees *contiguous* memory layout
>- `std::vector` is cache friendly
>-  can dynamically grow
>- no need to pre-allocated memory

### Adding Elements
```cpp
#include <vector>
std::vector<int> numbers;
// can have a vector of <int>, <double>, <string>, or <Person>
```
items can be added by invoking `numbers.push_back(x)`
`.push_back()` method can be invoked inside loops as well
```cpp
std::vector<std::string> lines; // will automatically grow its size
while ( ReadNextLineFromFile() )
{
	lines.push_back( GetCurrentLine() );
}
// getting the element count returns number of elements, not a size in bytes
cout << "Number of lines read from file " << lines.size();
```

### Iterating through elements
```cpp
vector<int> v = { ... };
// For each element stored in the vector
for (auto element : v) // <- works on copies
{
	cout << elem << ' ';
}
// if we want to modify elements IN-PLACE
for (auto& elem : v) // <- works on the original elements
{
	elemt *= 2;
}

for (auto const& elem : v) // <- observe (no modification) the element
// 'const' protects against element modification
// useful for vector of elem. that are 'not cheap' to copy
{
}
```

### Accessing Elements by Index (Very fast, O(1) Operation)
Vectors are accessed through *zero-based indexing*
> First element = v[0]
> Last element = v[size-1]
> **For access**, v[size] is out of bounds -> undef. behavior

Safe element access can be done with `vector::at` method
`v.at(index)` always bounds-check the index
throws `std::out_of_range` exception
`v[i]` prioritizes **maximum speed** (standard loops)
`v.at(i)` for unpredictable indices

### Removing Elements
`vector::clear` removes all elements
`std::erase` removes all elements that compare equal to the given value (C++20)
`std::erase_if` removes all elements that satisfy a given condition (C++20)
The *destructor* is automatically invoked on the removed elements

### Vector vs. Array

| `std::vector`                                                                               | `std::array`                                                                                       |
| ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| + feature-rich convenient container<br>+ resizable<br>- some overhead vs raw C-style arrays | + zero-overhead vs raw C-style arrays<br>- NOT resizable<br>- more basic container (less features) |
Both store elements in **contiguous memory locations**

```cpp
#include <array>
std::array<int, 4> a = {11, 23, 33, 44};
// equivalent to raw C-style array:
int a[4] = { 11, 23, 33, 44 };
// we can use array::at, array::operator[], array::size, etc.
// there is no array::push_back! size is *FIXED*
```