When designing a class, we might create **solid objects**** where it's always there, there's no polymorphism, it might be a copy:
- a `Person` (Class) might hold a string `firstName` and another string `lastName`
- a `Person` (Class) might have an `EmploymentContract` object within it
What if we wanted to "connect" that class to something else:
- a person *belongs* to a department
- a player *is in* a league
So we may reach for a **reference**. But doing this makes objects hard, or impossible, to copy or assign new values to
Therefore, it's more common to make that member variable a **pointer**:
- more flexible, but ALWAYS remember to check for null
- we should also take a pointers **lifetime** into account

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
	Resource r(&name);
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
```

### Special Member Functions
Destructor - cleans up when object goes out of scope
`Person::~Person()`
