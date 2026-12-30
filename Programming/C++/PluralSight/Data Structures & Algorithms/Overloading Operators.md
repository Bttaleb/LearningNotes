## Assignment Overload `operator=`
By default, *member-wise* copies are created. This means we end up with **shallow copies** of whatever objects we're trying to copy, so they end up sharing the same memory
To fix these, we need to write custom code that implements a **deep copy**

```cpp
                                    // ▼ takes `source` array as input (copy the source)
IntArray& operator=(const IntArray& source) {
// ▲ returns reference to destination object (this)
	
	// prevent self-assignment (x=x)
	if (&source != this) {
	// Do the copy...
	// Don't forget to release the previous array block
	// Implement proper deep-copy from 'source' to this
	}
	return *this; // < return 'this' back to the caller (must dereference)
}
```

### Copy-and-Swap Idiom
Reuses copy constructor
**Copy**:
1. start with initial array `A`
2. make a **deep copy** using copy constructor `C`
**Swap**:
3. swap target array `T` with previous copy `C`
> after the swap, target array `T` contains a deep copy of source array `A` made via the copy constructor

For the **copy-and-swap** idiom, you will need 3 ingredients in you class:
1. Copy constructor
2. Swap function -> swap array object *member-wise* (their pointer and size data members)
3. Destructor

```cpp
IntArray& operator=IntArray source)
{
	swap(*this, source);
	return *this;
} // destructor is called here!
```
### From Copying to Moving
Copy-and-swap is safe, but assigning from an existing array always pays for a **deep copy**: allocate a new block + copy every element, O(n)

That makes sense if we still need the source. But what if we don't?
```cpp
b = a;             // still need `a` -> deep copy is necessary
b = std::move(a);  // done with `a`  -> why copy it?
```
> In copy-and-swap, we *stole* the memory of a temporary copy.
> If the source itself is expendable, skip the copy and steal from it directly.

This is **move semantics**: transfer ownership of the memory instead of duplicating it, O(1)

| | Copy | Move |
|---|---|---|
| Memory | allocates a new block | takes the existing block |
| Cost | O(n) | O(1) |
| Source afterwards | unchanged | empty, in our `IntArray` |


## Move Constructor `IntArray(IntArray&& source)`
```cpp
			   // ▼ R-Value Reference; temp object: can safely <<steal>> the data
IntArray(IntArray&& source) noexcept
{
	// transger ownership (steal data) from source
	m_ptr_ = source.m_ptr_
	m_size = source.m_size_
	
	// clear source
	source.m_ptr_ = nullptr;
	source.m_size = 0;
}
```


## Subscript Operator Overloading `operator[]`

