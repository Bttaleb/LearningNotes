---
tags:
  - memory
source: Hands-on lab, Person/Resource project (Dec 2026)
description: "Experiments on a Person holding an optional Resource: empty optionals, independent copies, and when the copy constructor, copy assignment and destructor run"
date: 2026-12-12
---

# Memory Management Lab

Hands-on experiments for [[Memory Management]]. Each one starts with a prediction, then the result.

Code: `/Users/basseltaleb/Desktop/Projects/Coding Practice/C++/src/fundamentals/dangling_pointers`

## Experiment 1: a resource that isn't there

**Ask for a resource that isn't there.** Make a `Person Bob;` without calling `CreateResource`, and print his resource name. Then look at Bob.pResource in the debugger. *Predict*: what prints, and what does `Has Value` say?
- Nothing will print, `Bob` doesn't have a resource so `Has Value` will be false

## Experiment 2: give a resource back

**Give a resource back**. Write `void RemoveResource()` and `bool HasResource() const` for `Person`. An `optional` has `.reset()` and `.has_value()`. *Predict*: if Kate2 is a copy of Kate and you remove Kate's does Kate2 still have hers?
- Yes Kate2 will still have her resource because Kate2 is a copy construction of Kate

## Experiment 3: make the copies visible

**Make the copies visible**. In `Resource`, add a destructor, a copy constructor and a copy assignment operator that each print a message. The two copy functions must still copy `name`

`Person` holds a `std::optional<Resource>`, and copying just works (see [[Memory Management]]). But *which* functions are doing that work, and when? To find out, I wrote `Resource`'s copy constructor, copy assignment and destructor myself and made each one print a message.

### Does the left side already exist?

```cpp
Resource a("first");    // regular constructor
Resource b = a;         // copy constructor: b doesn't exist yet
Resource c("third");    // regular constructor
c = a;                  // copy assignment: c exists and holds "third"
}                       // destructors: c, b, a (last built, first destroyed)
```

Lines 2 and 4 both use **=**, so the symbol can't tell you which function runs. What matters is whether the object on the left already exists. If it doesn't, the copy constructor **creates** it. If it does, copy assignment **replaces** its value. Not existing is different from being empty: before line 2 there is no `b`, not a `b` holding `""`.

### Designing the three functions

```cpp
// creates name
Resource::Resource(const Resource& other) : name(other.name)
{
    std::cout << "copy constructor\n";
}

// replaces name
Resource& Resource::operator=(const Resource& other)
{
    std::cout << "copy assignment\n";
    name = other.name;
    return *this;
}

Resource::~Resource() { std::cout << "destructor\n"; }
```

Both copy functions only read the other object, so the parameter is `const`. The `&` matters most in the copy constructor. Passing by value makes a copy, and making a copy calls the copy constructor, which would need its own copy first, and so on forever. The compiler rejects it.

Because the copy constructor is creating `name`, it uses an initializer list. This **copies** the string: `name` is a plain `std::string`, so there are now two of them. The same syntax would **bind** if the member were a reference, like `ri(j)` in [[Reference & Pointer Members]].

In assignment, `name` already exists, so a normal **=** in the body replaces it. The function then hands back the object it ran on, which is what makes `c = b = a` work. `this` is that object's address, so `*this` is the object itself, and returning `Resource&` avoids one more copy.

The destructor needs no `delete`, because `name` is a `std::string` and frees its own characters.

> **Two meanings of `&`:** after a type (`Resource& x`) it means "reference to". Before a variable (`&x`) it means "address of". `*p` undoes the second one, going from an address to the object there.

### Watching it run

```cpp
void Person::CreateResource(std::string name)
{
    Resource r(name);   // regular constructor, no message
    pResource = r;      // create or replace?
}                       // r is destroyed
```

Calling this twice on Kate printed:

```
--- first
copy constructor
destructor
--- second
copy assignment
destructor
--- end
destructor
```

The same line, `pResource = r;`, ran two different functions. On the first call the optional was empty, so it had to create a `Resource`. On the second it already held `"first"`, so it replaced the value. Each call also destroyed its local `r`, and the last `destructor` is Kate's own `Resource` going when `main` ends.

It balances: three `Resource`s were created (two `r`s and Kate's) and three were destroyed. Assignment creates nothing, so it doesn't count. More destructions than creations would be a double delete, and fewer would be a leak.

## Experiment 4: make the copies disappear

In that version, `r` only exists to be copied and thrown away. `emplace` skips it and builds the `Resource` inside the optional, straight from the string:

```cpp
pResource.emplace(name);
```

```
--- first
--- second
destructor
--- end
destructor
```

The first call prints nothing, which looks broken but isn't: only the regular constructor ran, and it has no message. On the second call, `emplace` always builds a new `Resource`, so the old `"first"` is destroyed to make room. That makes two created and two destroyed.

So use `emplace` when you have the ingredients, and **=** when you already have a finished object.

## Back to zero

The three functions were only there to make the copies visible. Once they're deleted, the compiler's own versions do the same work without the messages. That's the rule of zero, and now I know what it's writing for me.

## Questions I had along the way

**Is the constructor called `Resource`?** Yes. Every constructor has the class's name and no return type. A class can have several (overloading), and what you pass in picks one: a string runs the regular constructor, a `Resource` runs the copy constructor.

**What's the difference between `&Resource other`, `Resource& other` and `Resource &other`?** The last two are identical, since the spacing doesn't matter. The first doesn't compile, because in a declaration `&` goes after the type.

**Isn't `Resource` the object itself and `Resource&` the copy?** It's the other way around. `Resource&` is another name for an object that already exists, while plain `Resource` makes a separate one.

**Why return `*this` and not `this` or `&name`?** `this` is the object's address, and `&name` is the address of the string inside it. The function has to return the object itself, and `*this` is how you get from the address to the object.

**Why is it `Resource& Resource::operator=` and not `Resource::Resource& operator=`?** The return type comes first, and `Resource::` goes directly in front of the function's name, which is `operator=`.

## Check yourself

**1. `Resource d = c;` and `d = c;` look almost the same. Which function does each one call, and how can you tell?**
The first calls the copy constructor, because `d` is being created on that line. The second calls copy assignment, because `d` already exists.

**2. Why can't the copy constructor take its parameter by value?**
Making the by-value copy would call the copy constructor again, which would need another copy, forever. A reference copies nothing, so the body can start.

**3. What would the = version print if `CreateResource` were called a third time? What about the `emplace` version?**
The **=** version prints `copy assignment` then `destructor`, the same as the second call, because the optional already holds a `Resource`. The `emplace` version prints one `destructor`, for the old `Resource` being cleared out.
