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

Person Kate;
Kate.CreateResource("name"); // `Kate.pResource`, pResource points to "name"
Person Kate2;
Kate2.CreateResource("different"); // `Kate2.pResource`, pResource is freed from "name" (Kate lost its resource), pResource now points to Kate2's name; "different"
```
The past solution to this was manual memory management
```cpp
class Person
{
private:
	Resource* pResource = nullptr;
	
public:
	void CreateResource(string name);
	
// Default constructor - takes no parameters (init pResource to nullptr)
	Person() = default 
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
}
```
We might not want this solution because of the sheer amount of work it takes to implement these functions inside our classes
```cpp
// Person.cpp
void Person::CreateResource(string name)
{
	delete pResource;
	pResource = new Person(name);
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
}
```
### Standard Library smart pointers
Use classes someone else wrote to take care of details properly
- since these aren't real pointers we don't to worry about new, deleting, etc.

```cpp
// Person.h
#include <optional>
class Person
{
private:
	// stuff like name, contact info etc.
	optional<Resource> pResource = nullptr;
}
public:
	void CreateResource(string name);
	std::string GetResourceName() const
		{ return pResource ? pResource->GetName() : "" };
		
	Person() = default;

// Resource.h
class Resource
{
private: 
	string name;
public:
	Resource(string n);
	string GetName() const { return name; }
}


```
