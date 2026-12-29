Once data is stored in a container (like a std::vector) we can search and sort through that data
We can store in either a random order, or sorted inside the container

### Searching for an Element in a `std::vector`
Using `std::find`, we can search for an element in a vector
C++ uses a special architecture within the standard library for its algorithms
- On one side is the **containers** (vectors, arrays, etc)
- On the other side are the **algorithms** implemented by the standard library
These algorithms DON'T operate directly on containers (not member functions of containers)
Instead, these standard library algorithms operate on *intermediary* elements called iterators

What is an iterator?
- a pointer on steroids
An arrow points to a specific element in our container
An iterator can move, scanning the various elements stored within our container
Think of iterators as the *wires* that connect algorithms to containers

### Searching with std::find algorithm
```cpp
// Find value in vector v
auto it = std::find( v.begin(), v.end(), value );
```
While the *begin* iterator points to the first element in our vector, the *end* iterator points 1 past-the-last element
If the element is found, an *iterator* pointing to it is returned
Else, (it wasn't found) the end *iterator* is returned
Now how do we get the actual value of the element?
> dereference the pointer with `*it` syntax to get the associated value

This design (decoupling algorithms from containers using *iterators*) is very powerful and extensible
- we can use the same algorithm on different types of containers
`std::find` can be used on:
- `std::vector`
- `std::array`
- and Raw C-style arrays
- Custom vectors

### Member vs. Non-member Syntax for begin() and end()
It turns out, compile-time errors can happen when using member syntax on data structures that don't have begin and end methods (e.g. raw C-style arrays)
- we can use a more generic find/search
```cpp
// Find value in the vector v: non-member syntax for begin and end (more generic & flexible)
auto it = std::find( begin(v), end(v), value );
```

### Customizing Searches with `std::find_if`
What if we wanted to search for a specific person with given name (vector of Person instances)
```cpp
// Find an item in the container that satisfies a given predicate
auto it = std::find_if( begin(v), end(v), <Custom predicate> );
// our custom predicate returns 'true' when its input param matches custom criteria
auto it = std::find_if( begin(persons), end(persons), 
						[](Person const& p) {
							return p.GetName() == "Connie";
						});
```
We can use a lambda to specify the custom predicate

### Searching with the Ranges Library
Extends and generalizes existing algorithms and iterators using `ranges`
```cpp
#include <ranges>
auto it = std::ranges::find( v, element );
```
- no need to specify *begin* and *end*

### Runtime Asymptotic Complexity and Big-O notation
C++ STL guarantees runtime efficiency
- the runtime is a measure/estimation of an algorithms efficiency and performance
`std::find` is guaranteed to be a linear search time O(N), where N is the number of items in our container

### Searching faster with Binary search
Linear search: O(N)
Binary search: O(logN) -> for large values of N (1 million elements), we have a *lower* altitude which is faster for searching than linear 
- binary search requires elements to be stored in **sorted** order

### STL implementation of Binary Search
```cpp
// Find values in the *sorted* vector v
auto it = std::lower_bound( begin(v), end(v), value );
// faster than linear `std::find` BUT elements MUST be already sorted
```

### Sorting with std::sort
```cpp
// sort the elements in v
std::sort( begin(v), end(v) );
// we can customize sorting criteria by passing a third value
std::sort( begin(v), end(v), CustomComparator)
// CustomComparator might look like...
[](auto elem1, auto elem2) {
	// custom criteria for comparing elem1 and elem2
	...
}
```