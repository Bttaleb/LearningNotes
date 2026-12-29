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
## Variations on Finding
- `find_if_not` - finds things that don't meet the predicate
- `find_first_of` - don't have a rule like "it's an odd number", but you also don't have a single value (set up pair of iterators of values willing to accept)
- `search` - looks for subsequence, you want to find a series of values in order (you get back an iterator to the first element of the first occurrence of the subsequence)
- `find_end` - does the same thing as `search`, but gives back an iterator to the first element of the **last** occurrence of the subsequence
- `search_n` - looks for consecutive instances, either of a value, or elements that satisfy a predicate, or elements that don't satisfy a predicate
- `adjacent_find` - finds consecutive instances that have the same value

### Reverse Iterators
```cpp
// you have some collection v
auto two = find( begin(v), end(v), 2 ); // <- finds first element w value 2 (start at beginning)
auto rtwo = find( rbegin(v), rend(v), 2 ); // <- finds last element w value 2 (start at end)
```
> same function call, only difference being the iterator
* **`rbegin()`** points directly to the **last element** (`7`).
* **`rend()`** points **one before the first element** (past the left boundary).

```text
       begin                               rbegin
         │                                   │
         ▼                                   ▼
┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐
│     │  1  │  2  │  3  │  4  │  5  │  6  │  7  │     │
└─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘
  ▲                                                ▲
  │                                                │
 rend                                             end
```

#### Key Rules 
* **Advancing (`++rit`) moves left:** Incrementing a reverse iterator (`++rit`) steps backward through the container (`7 → 6 → 5 ... → 1`).
* **Never dereference `rend()` or `end()`:** Both gray outer boxes are sentinel positions outside the container's valid elements.
* **Converting to a regular iterator:** `rit.base()` returns a forward iterator pointing **one position to the right** of the element `rit` refers to (e.g., `rbegin().base() == end()`).

### Iterator Arithmetic
> Iterators can be 
## Removing Elements
- `remove()` - takes things our based on a value
- `remove_if()` - takes things out based on a lambda (true or false)
> When this is done on a vector, **un-removed** elements get copied towards the beginning of the collection. Meanwhile, old copies may be left at the end of the collection *unchanged*

Both functions return an **iterator** - our logical end, or *stopping boundary* for a specific subrange

*Under the hood*:
> Algorithms can't resize containers, since `remove` and `remove_if` only receive iterators and not the vector themselves, they have no way of shrinking the container's `.size()` or free memory

Instead of deleting, they'll copy/move the new elements forward and create a **logical end**, leaving the old elements still in the vector.
- in this case, `v.erase(new_end, v.end())` must be called