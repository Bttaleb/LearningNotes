## Pointers
```cpp
int i = 0;
// a reference MUST be initialized when declared and it can't be rebound to refer to something else later
int& ri = i; 
// ri is an integer reference(&) to i. two names for the same piece of memory: ri, i = 0
ri++; // increments the reference to i: i, ri = 1

int* pi = &i; // pi holds the address of i: *pi = 1
// to use a pointer, we want to dereference it to extract the value
// initialize an integer k, and instantiate it to the value of pi(1)
int k = *pi; // i, ri, pi, k = 1

*pi = 7; // put 7 into the address that pi points to: i, ri, pi = 7 | k = 1;
// remember pi points to i, ri references i, and k was set to pi's old value (1)
(*pi)++; // increment the value of pi: i, ri, pi = 8 | k = 1;

int j = 2
pi = &j; // assign the address of j to pi, no longer points to i: pi = 2

pi = nullptr; // pi points to nothing;
if (pi) { // doesn't run
	(*pi)++; 
}
```
## The free store & manual memory management
Using a pointer that points to something that doesn't exist anymore may:
- crash your program
- overwrite the value of an unrelated variable
- cause security vulnerabilities and bugs
### How can we make sure we don't use something out of its scope or lifetime?
**Problem**: The dangling pointer
```cpp
void Person::CreateResource(string name)
{
	Resource r(name);
	pResource = &r; // pResource Points to r (a Resource that holds a string)
}
// pResource no longer points to anything (holds a dangling pointer)

Person Kate;
Kate.CreateResource("name");
```
- `{}` Every variable has a scope-from declaration to close brace
- A variable cannot be used after it has gone out of scope
- A pointer to something that is out of scope will not work as you expect

What if we need to be able to create something in a function, but have it last longer than the function?
- C++ has the *free store* or *heap*
Before:
```cpp
void Person::CreateResource(string name)
{
	Resource r(name);
	pResource = &r;
}
```
After:
```cpp
void Person::CreateResource(string name)
{
	pResource = new Resource(name); 
	// "new" allocates memory on the free store for pointer "pResource"
}

Person Kate;
Kate.CreateResource("name");
Kate.CreateResource("another"); // !!!
```
But what if we call `CreateResource()` twice? How does `pResource` point to both?
- It doesn't. pResource now Points to `another`, leaving us having to "clean up" our **memory leak** caused by not freeing our first resource, `name`
Now:
```cpp
void Person::CreateResource(string name)
{
	delete pResource; // calling delete on a null pointer doesn't do anything
	pResource = new Resource(name);
}

Person Kate;
Kate.CreateResource("name"); // `Kate.pResource`, pResource points to "name"
Person Kate2;
Kate2.CreateResource("different"); // Kate2 has her own pResource (it was null), so Kate still has "name"
```
### Two owners, one resource
The trouble starts when a `Person` is copied. Without a copy constructor, the compiler copies each member as is, and for a pointer that means copying the **address**, not the `Resource`.
```cpp
Person Kate;
Kate.CreateResource("first");    // Kate.pResource = 0x100
Person Kate2 = Kate;             // Kate2.pResource = 0x100 too: one Resource, two owners
Kate2.CreateResource("second");  // deletes 0x100, then points Kate2 at a new Resource
Kate.GetResourceName();          // undefined behavior: Kate still points at 0x100
```
The null check can't catch this. Kate's pointer isn't null, it's *stale*: the check says there's an address, not that anything still lives there. Adding only a destructor makes it worse, because Kate would delete `0x100` a second time.

With `std::optional<Resource>`, the same copy duplicates the `Resource` itself, so each person has their own and changing Kate2 leaves Kate alone. See [[Reference & Pointer Members]] for the same address-copying behavior.

The past solution to this was manual memory management
```cpp
class Person
{
private:
	Resource* pResource = nullptr;
	
public:
	void CreateResource(string name);
	
// Default constructor - takes no parameters (init pResource to nullptr)
	Person() = default;
// Copy constructor - build a person from another person (don't copy the pointer)
	Person(Person const& p);
// Destructor (cleans object when done with it)
	~Person();
// Assignment operator (takes existing person object and overwrites it with another)	
	Person& operator=(const Person& p);
// Move constructor
	Person(Person&& p) noexcept;
// Move assignment operator
	Person& operator=(Person&& p) noexcept;
};
```
We might not want this solution because of the sheer amount of work it takes to implement these functions inside our classes
```cpp
// Person.cpp
void Person::CreateResource(string name)
{
	delete pResource;
	pResource = new Resource(name);
}
Person::Person(Person const& p)
{ 
// If we wanted to construct a new person using the values in an existing person, we'd want to use a helper function `GetResourceName()` to get the string
	pResource = new Resource(p.GetResourceName());
}

// Person.h
class Person
{
	//...
public:
	std::string GetResourceName() const
	{
		return pResource ? pResource -> GetName() : "";
	}
};
```
### Let the Standard Library manage it (rule of zero)
Use classes someone else wrote to take care of details properly
- `optional` isn't a pointer: it holds the `Resource` itself, plus a "have one?" flag, so there's no `new` or `delete`
- if every member cleans up after itself, you write **zero** special member functions

```cpp
// Person.h
#include <optional>
class Person
{
private:
	// stuff like name, contact info etc.
	std::optional<Resource> pResource; // starts empty (std::nullopt)
public:
	void CreateResource(string name);
	std::string GetResourceName() const
		{ return pResource ? pResource->GetName() : ""; }
		
	Person() = default;
};

// Resource.h
class Resource
{
private: 
	string name;
public:
	Resource(string n);
	string GetName() const { return name; }
};


```


### std::optional
- ideal for single item that may or may not exist
- has member functions including `has_value()` and `value()`
- has operator overloads for `*` and `->`, and Boolean conversion
### std::string
- keeps the characters on the free store, manages them for you
### std::vector
- keeps the elements of the vector on the free store, manages them for you
### std::expected
- holds one of two possibilities (not on the free store)
- "heres your answer or heres an error object explaining why you don't have an answer"