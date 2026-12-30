## Assignment Overload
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
IntArray& operator=(const IntArray& source)
{
	swap(*this, source);
	return *this;
} // destructor is called here!
```
