---
tags:
  - memory
  - error-handling
source: "PluralSight (C++ video)"
description: "Why a reference member poisons assignment, and why a pointer member forces you to answer 'what does nothing mean?'"
date: December 9, 2026
---

# Reference & Pointer Members

The whole lesson turns on one distinction. A **reference is welded** to a thing at construction and can never be re-seated — it is a permanent second name for an existing object. A **pointer is a signpost**: it holds an address, it can point at nothing (`nullptr`), and you can repaint it to point somewhere else later. Everything that follows — a class that won't let you assign it, a function that crashes on a null, a design decision you can't avoid — falls out of that single difference.

Worked example lives at `/Users/basseltaleb/Desktop/Projects/Coding Practice/C++/member_variables.cpp`.

## A reference member quietly poisons your class

Give a class a reference member and something surprising happens the moment you try ordinary things with it:

```cpp
class ReferenceMember {
    int& ri;                              // welded to one int, forever
public:
    ReferenceMember(int& j) : ri(j) {}    // bind ri to j at construction
    int reportvalue() { return ri; }
};

int j = 0;
ReferenceMember rm(j);
ReferenceMember rm2 = rm;   // copy CONSTRUCTION — compiles fine
rm = rm2;                   // copy ASSIGNMENT  — does NOT compile
```

When you write `rm2 = rm` for a *brand-new* object, that's the **copy constructor**: the compiler builds `rm2` by binding its `ri` to the same `int` as `rm.ri`. Fine. But `rm = rm2` on an object that *already exists* is the **copy assignment operator**, and the compiler refuses to generate one — the error reads *"operator= … is a deleted function."* It has to refuse, because assignment would mean re-seating `ri` to point at a different `int`, and a reference can never be re-seated. That asymmetry — construction allowed, assignment deleted — is the tell.

This is the whole reason people say *don't put reference members in classes*. You could hand-write an `operator=`, but it gets ugly fast, and you've bought yourself nothing. (A class whose assignment the compiler silently deletes is a class that mysteriously fails to compile the first time someone sticks it in a `std::vector` or reassigns it in a loop.)

## A pointer member is rebindable — and that's the point

Swap the reference for a pointer and the class behaves normally again:

```cpp
class PointerMember {
    int* pi = nullptr;                          // a signpost to nothing, by default
public:
    PointerMember(int* pj) : pi(pj) {}
    int reportvalue() { return pi ? *pi : -9999; }
    void setpointer(int* p) { pi = p; }         // repaint the signpost — legal
};
```

Copy construction, assignment, re-pointing — all of it just works, because copying a pointer only copies an address. The freedom a reference denies you is exactly the freedom a pointer grants.

But the freedom has a price: a pointer can point at nothing. Note there is **no default constructor** here — I only wrote one taking an `int*` — yet that doesn't save me, because `nullptr` *is* a valid `int*`. I can construct a perfectly legal `PointerMember(nullptr)`, and now `reportvalue` is one dereference away from disaster.

## "Check for null" means check the *pointer*, not the value

This is the bug I actually wrote. My first `reportvalue` was:

```cpp
return *pi ? *pi : -INT_MIN;   // WRONG — on two counts
```

- The condition is `*pi`, and the `*` is the **dereference** — it follows the signpost and reads the int *first*, then asks whether that int is truthy. If `pi` is null, I've already read from address `0` and crashed before the `?` ever chooses a branch. Reading `*pi ?` as "if pi exists" is the trap: `*pi` *assumes* pi is valid and goes there; the `?` only inspects what it found.
- Even with a valid pointer, a pointed-to value of `0` is falsy, so a legitimate pointer to `0` would wrongly return the signal value. The question "is there something here?" is about the **signpost**, not what's written at the far end.

(And `-INT_MIN` is undefined behaviour on top of all that — negating `INT_MIN` overflows a signed int, since there's no positive `+2147483648`.)

The fix tests the pointer itself, before any star:

```cpp
return pi ? *pi : -9999;   // pi = just the address: null is false, a real address is true
```

> The signpost-and-destination mental model: you can't read what a sign points to until you've confirmed the sign points *anywhere*. Check `pi`, not `*pi`.

## The real question: what does "nothing" mean?

Here's the part that isn't a code trick. Once you admit the pointer might be null, *you the designer* have to answer: what do I return when I'm asked for a value and there isn't one? There's no right answer the language can give you — you pick a **signal value** (`-9999`, `-1`, whatever is impossible in the caller's context) and then the calling code is obliged to check for it instead of blindly using the number.

You will almost never write a class holding `int*`. But you will constantly write classes holding pointers to *other objects* — an `Employee` with a pointer to their manager, a `Soldier` with a pointer to their general. The moment some employees have no manager, "call a method through this pointer" forces the same decision: do nothing? return a default? And again — the fix always starts by checking whether the pointer is null, then deciding, deliberately, what to do when it is.

## Connections

- [[Memory Management]] — the underlying pointer/reference mechanics, plus `std::optional`, the type-safe way to say "a value that may not exist" (it answers this note's design question so you don't have to invent sentinels). Also where `std::expected` lives, the "answer or an explanation of why there's none" pattern.
- [[3.4 Uninitialized Variables & Undefined Behavior]] — dereferencing a null pointer *and* the `-INT_MIN` overflow are both UB; a crash is the *lucky* outcome.
- [[6.3 Signed vs. Unsigned Integers]] — why `-INT_MIN` overflows: it falls outside the signed range.

**Swift bridge (worth a note of its own):** C++ hands you the null-pointer problem and trusts you to remember the check. Swift's `Optional` is this exact design decision baked into the type system — the compiler *forces* the null check (`if let` / `guard let`) before you can touch the value, and `nil` is the principled version of a sentinel. The C++ `std::optional` above is Swift's `Optional` ported back. The reference-vs-pointer split also echoes Swift's value-vs-reference (class) semantics.

### Initialization vs Instantiation Mental Model

| What                                                     | Verb            | Where                                              |
| -------------------------------------------------------- | --------------- | -------------------------------------------------- |
| `rm`, `pm` (the *objects*)                               | *instantiated*  | at declaration line                                |
| `ri`,`pi` (the **members** or variable's starting value) | **initialized** | constructor's `: ri(j)` list                       |
| `int i = 1;`                                             | initialized     | plain variables, no class, so never "instantiated" |
