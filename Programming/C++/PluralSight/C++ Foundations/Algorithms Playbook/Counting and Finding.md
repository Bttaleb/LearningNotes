> Finding particular elements within a collection or counting how many times an element in a collection occurs

## Counting Values
### Count

*Raw Loop*
```cpp
// count how many entries
// have the target value (2)
int twos = 0;
int const target = 2;
for (size_t i = 0; i < v.size(); ++i)
{
	if (v[i] == target)
	{
		twos++;	
	}
}
```
*Three One-Liners*
```cpp
int const target = 2;
int twos = count(v.begin(), v.end(), target);
// or:
int twos = count(begin(v), end(v), target);
// or:
int twos = std::ranges::count(v, target);
```

### Count If
> Counting elements that meet a condition
- use a lambda
*Raw Loop*
```cpp
int odds = 0;
for (auto elem : v)
{
	if (elem % 2 != 0) { odds++; }
}
```
*One Function Call*
```cpp
auto odds = count_if(begin(v), end(v), 
					[](auto elem) { return elem % 2 != 0; });
// or:
auto odds = std::ranges::count_if(v, 
					[](auto elem) { return elem % 2 != 0; });
```

### Why Count?
>Sometimes we want to know if **all**, **any**, or **none** of a set of elements are *processed*

To ask the actual question, the STL provides us with
- `std::all_of()`
- `std::any_of()`
- `std::none_of()`
Each takes a start, an end iterator, and a predicate
- usually a lambda
- returns true or false

## Finding
> Search for the first element with a specific value: `find()`
> First element meeting a condition: `find_if()` 
> Returns an iterator: if `end` is returned (element after the last element in the array), then it wasn't found; otherwise, dereference the iterator to do something it it

What if we didn't *just* want to find the first element in a collection that meets some particular condition? Or, repeatedly find elements and do something to them

We might use an algorithm like this which may be prone to bugs
```cpp
auto it = begin(v);
while (it != end(v)) // 'end' is the element after the last one
{
	it = find_if(it, end(v), [](auto elem) { return elem % 2 != 0; });
	if (it != end(v)) // make sure to check it's not end FIRST
	{
		//process in some way
		++it;	
	}
}
```
Instead we can use **Range Views**
- setup a filter, and loop through the filtered view
```cpp
auto odds = v |
std::ranges::views::filter(
	[](auto elem) { return elem % 2 != 0; });
for (auto& elem : odds) // 'odds' loops through the entire view
{
	//process in some way
}
```
> The view will filter the collection down to only elements that return `true` from this condition


| Design Aspect  | Manual `while` + `find_if`                                                                                                      | Range View(`views::filter`)                                                                                     |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Bug Surface    | High - forgetting `++it` causes an infinite loop, and forgetting `if (it != end(v))` dereferences `end(v)` (undefined behavior) | Low - iteration and end-of-range checks are handled automatically by range-based `for` loop                     |
| Readability    | Imperative ("how" to step through memory with iterators and nested checks)                                                      | Declarative ("what" you want: filter `v` for odd numbers, then process each one)                                |
| Memory & speed | Zero extra allocations, but boilerplate heavy                                                                                   | Also **zero extra allocations** - views are *lazy* (doesn't copy elements into new vector; evaluate on the fly) |
| Composability  | Hard to extend - adding a second condition or transformation required nested logic or temp. variables                           | Easy to chain with                                                                                              |
