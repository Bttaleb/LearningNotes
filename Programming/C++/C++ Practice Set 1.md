---
tags:
  - memory
  - error-handling
source: "Generated from my C++ / Programming notes (Dec 2026)"
description: "Self-test on chapters 2–6, PluralSight memory notes and CodeSignal vectors: recall, predict-the-output, challenge-your-notes, and implementation problems"
date: 2026-12-14
---
# C++ Practice Set 1

Built from: [[How C++ Works]] · [[3.1 Comments, Whitespace, Formatting, Printing]] · [[3.2 Variables , Objects, Initialization]] · [[3.4 Uninitialized Variables & Undefined Behavior]] · [[3.5 Literals, Operators, & Expressions]] · [[Most Vexing Parse]] · [[Unspecified & Implementation-Defined Behavior]] · [[4.1 Declarations, Definitions, & Multiple Code Files]] · [[4.2 Preprocessor & Header Guards]] · [[4.3 Functions, Parameters, Arguments, & Return Values]] · [[4.4 Scope]] · [[4.5 Namespaces]] · [[4.6 Anonymous Functions]] · [[6.2 Object Sizes]] · [[6.3 Signed vs. Unsigned Integers]] · [[Memory Management]] · [[Memory Management Lab]] · [[Reference & Pointer Members]] · [[Understanding C++ Vectors and Strings]] · [[Two Pointers]]

**How to use this page**
- Answers are folded. Commit to an answer (write it down) *before* opening one.
- For "predict the output": predict, then compile and run it. `g++ -std=c++20 -Wall -Wextra file.cpp && ./a.out`
- Every predict-the-output answer here was checked with g++ (64-bit Linux).
- Sections get harder as you go. Part D is where the real skill gets built: don't skip it.

---

## Part A: Recall (multiple choice)

**A1.** You build `main.cpp` and `add.cpp`. You get `undefined reference to 'add(int, int)'`. Which stage produced it?
a) preprocessing  b) compilation  c) assembly  d) linking

> [!success]- Answer
> **d) linking.** The compiler accepted the call because a declaration was visible. The linker then searched every object file for the *definition* and found none. "undefined reference" = linker; "was not declared in this scope" = compiler.

**A2.** Which line fails to compile?
a) `int w = 4.5;`  b) `int w(4.5);`  c) `int w{4.5};`  d) `int w{};`

> [!success]- Answer
> **c).** List initialization rejects narrowing conversions. a) and b) compile and silently drop the `.5`, which is exactly why braces are preferred.

**A3.** What does `std::string name();` declare?
a) an empty string  b) a string with an unspecified value  c) a function returning `std::string`  d) a compile error

> [!success]- Answer
> **c).** The most vexing parse. If it *can* be read as a function declaration, it *is*. Fix: `std::string name{};` or `std::string name;`.

**A4.** Which one is **undefined** behavior (not unspecified, not implementation-defined)?
a) the order `getA()` and `getB()` run in `getA() + getB()`
b) `sizeof(int)` being 4
c) printing an `int` that was declared as `int x;` and never given a value
d) `7 / 2` evaluating to 3

> [!success]- Answer
> **c).** a) is *unspecified*. b) is *implementation-defined*. d) is fully defined integer division.

**A5.** A header guard (`#ifndef X_H / #define X_H / #endif`) protects against:
a) the same function defined in two different `.cpp` files
b) the same header being pasted twice into **one** translation unit
c) all linker errors
d) circular includes between `.cpp` files

> [!success]- Answer
> **b).** Guards work per translation unit. If two `.cpp` files each include a header that *defines* a non-inline function, you still get two definitions at link time, because each TU gets its own copy. That's why headers hold declarations (or `inline` definitions).

**A6.** `-7 / 2` and `-7 % 2` evaluate to:
a) `-4` and `1`  b) `-3` and `-1`  c) `-3` and `1`  d) `-4` and `-1`

> [!success]- Answer
> **b).** Integer division truncates toward zero, so `-3`. The remainder takes the sign of the left operand, so `-1`. (The check: `(-7/2)*2 + (-7%2)` must equal `-7`.)

**A7.** `Resource b = a;` (where `a` is an existing `Resource`) calls:
a) the copy assignment operator  b) the copy constructor  c) the default constructor and then assignment  d) the destructor of `b`

> [!success]- Answer
> **b).** `=` in a *declaration* means construction: `b` doesn't exist yet. The test from your lab: does the left side already exist?

**A8.** Why must a copy constructor take `const Resource&` and not `Resource`?
a) it's a style rule  b) passing by value would need to call the copy constructor to make the parameter, which recurses forever  c) `const` is required for all constructors  d) references are faster for small types

> [!success]- Answer
> **b).** The compiler rejects the by-value version for this reason.

**A9.** Which lambda storage has **no** call overhead and can be inlined?
a) `auto f{ [](int n){ return n > 0; } };`
b) `std::function<bool(int)> f{ [](int n){ return n > 0; } };`
c) both equally
d) neither: lambdas always allocate

> [!success]- Answer
> **a).** `auto` keeps the lambda's real, unnamed type. `std::function` erases the type and calls through an indirection.

**A10.** In a class `PointerMember { int* pi; ... }`, which is the correct "is there a value?" check?
a) `return *pi ? *pi : -1;`  b) `return pi ? *pi : -1;`  c) `return &pi ? *pi : -1;`  d) `return pi != 0 ? pi : -1;`

> [!success]- Answer
> **b).** Check the signpost (`pi`) before following it (`*pi`). a) dereferences first, so it crashes on null and also misreads a pointer to `0`. (This was your own bug in [[Reference & Pointer Members]].)

---

## Part B: Predict the output

Write your prediction, then run it.

**B1. Shadowing**
```cpp
#include <iostream>
int x{1};
int main() {
    int x{2};
    {
        int x{3};
        std::cout << x << ::x;
    }
    std::cout << x << '\n';
}
```

> [!success]- Answer
> `312`. The innermost `x` is 3. `::x` skips every local and goes to the global 1. After the block, the outer local `x` (2) is visible again.

**B2. References and pointers**
```cpp
int i{1};
int& r{i};
int* p{&i};
int k{*p};
r += 4;
*p *= 2;
p = &k;
*p = 9;
std::cout << i << ' ' << k << '\n';
```

> [!success]- Answer
> `10 9`. `k` copied the value 1 (it's its own object). `r += 4` → i = 5. `*p *= 2` → i = 10. Then `p` is re-seated to `k` (pointers can be, references can't), and `*p = 9` writes into `k`.

**B3. `std::cin` extraction**
The program reads two ints: `std::cin >> a; std::cin >> b;` (both initialized with `{}`). What's printed for `a` and `b` for each input?
1. `42abc 7`
2. `3.9 7`
3. `9999999999 7`

> [!success]- Answer
> 1. `42 0`. `42` is extracted and `abc` stays in the buffer. The next `>>` hits `a`, fails, sets `b` to 0 and puts `cin` in a failed state. The `7` is never read.
> 2. `3 0`. Same idea: `.9` is left behind and `b`'s extraction fails on the `.`. (Your 3.1 quiz answered "fraction dropped". True for `a`, but the leftovers poison the *next* read.)
> 3. `2147483647 0`. Out-of-range input clamps to `INT_MAX` *and* sets the fail state, so `b` fails too.
>
> **Lesson:** after a failed extraction, you must `std::cin.clear()` and `std::cin.ignore(...)` before reading again (see D2).

**B4. Function-like macro**
```cpp
#define TWICE(n) n * 2
std::cout << TWICE(3 + 1) << '\n';
```

> [!success]- Answer
> `5`, not 8. The preprocessor pastes text: `3 + 1 * 2`. This is why your notes call function-like macros unsafe. A function (or `constexpr` function) receives a *value*, not text.

**B5. Lambda captures (preview of 4.7)**
```cpp
int n{10};
auto byVal{ [n]()  { return n; } };
auto byRef{ [&n]() { return n; } };
n = 20;
std::cout << byVal() << ' ' << byRef() << '\n';
```

> [!success]- Answer
> `10 20`. `[n]` copied 10 into the lambda when it was *created*. `[&n]` holds a reference, so it sees the later change. That's also why `[&base]` in your `makeAdder` example dangles: the reference outlives `base`.

**B6. Unsigned wraparound**
```cpp
unsigned int u{0};
u = u - 1;
std::cout << (u > 0) << '\n';

std::vector<int> v{};
std::cout << v.size() - 1 << '\n';
```

> [!success]- Answer
> `1`, then `18446744073709551615`. Unsigned arithmetic wraps modulo 2ⁿ (this *is* defined, unlike signed overflow). `v.size()` is an unsigned `size_t`, so `0 - 1` becomes the largest 64-bit value.
>
> **Connect it:** this is why `for (int i = 0; i < v.size(); i++)` triggers `-Wsign-compare`, and why `for (size_t i = 0; i <= v.size() - 1; i++)` on an empty vector runs ~forever.

**B7. `sizeof` and padding**
```cpp
struct A { char c; int i; char d; };
struct B { char c; char d; int i; };
struct C { double d; char c; int i; char e; };
std::cout << sizeof(A) << ' ' << sizeof(B) << ' ' << sizeof(C) << '\n';
```

> [!success]- Answer
> `12 8 24`.
> - A: c@0, pad 1–3, i@4–7, d@8, tail pad 9–11 → 12
> - B: c@0, d@1, pad 2–3, i@4–7 → 8
> - C: d@0–7, c@8, pad 9–11, i@12–15, e@16, tail pad to 24 (a multiple of 8, the alignment of `double`)
>
> Try it: reorder C to get 16.

**B8. When do the special members run?**
```cpp
struct Tracer {
    Tracer()                          { std::cout << "ctor "; }
    Tracer(const Tracer&)             { std::cout << "copy-ctor "; }
    Tracer& operator=(const Tracer&)  { std::cout << "copy-assign "; return *this; }
    ~Tracer()                         { std::cout << "dtor "; }
};
void byValue(Tracer) {}
void byRef(const Tracer&) {}

int main() {
    {
        Tracer a;
        Tracer b = a;
        Tracer c;
        c = b;
        std::cout << "| ";
    }
    std::cout << '\n';
    {
        Tracer t;
        std::cout << "| ";
        byValue(t);
        std::cout << "| ";
        byRef(t);
        std::cout << "| ";
    }
}
```

> [!success]- Answer
> ```
> ctor copy-ctor ctor copy-assign | dtor dtor dtor
> ctor | copy-ctor dtor | | dtor
> ```
> Line 1: 3 objects created, 3 destroyed, in reverse order (c, b, a). Assignment creates nothing.
> Line 2: pass-by-value *constructs* a parameter (copy-ctor) and destroys it when the function returns. Pass-by-`const&` costs nothing. This is the practical reason for `const&` parameters on anything bigger than an `int`.

**B9. Algorithms + lambdas**
```cpp
std::vector<int> v{5, 12, 8, 130, 44};
std::cout << std::count_if(v.begin(), v.end(), [](int n){ return n % 2 == 0; }) << ' ';
auto it = std::find_if(v.begin(), v.end(), [](int n){ return n > 200; });
std::cout << (it == v.end()) << '\n';
```

> [!success]- Answer
> `4 1`. Four evens (12, 8, 130, 44). Nothing is > 200, so `find_if` returns `v.end()`. Dereferencing `*it` here would be undefined behavior, so you **always** compare against `end()` first (same rule as checking a pointer for null).

**B10. Does it link?**
```cpp
// add.cpp
namespace BasicMath { int add(int x, int y) { return x + y; } }

// main.cpp
#include <iostream>
int add(int x, int y);           // forward declaration
int main() { std::cout << add(3, 4) << '\n'; }
```
`g++ main.cpp add.cpp`. What happens, and at which stage?

> [!success]- Answer
> **Linker error:** `undefined reference to 'add(int, int)'`. `main.cpp` declared a *global* `add`. The only definition is `BasicMath::add`, a different name. Each file compiles fine on its own. Fix: put the forward declaration inside `namespace BasicMath { ... }` (ideally in `add.h`) and call `BasicMath::add`.

---

## Part C: Challenge your notes

Each item quotes something from your own notes that is wrong, incomplete or misleading. Find the problem *before* opening the answer, then fix the note.

**C1.** [[6.3 Signed vs. Unsigned Integers]]:
```cpp
int x { 2'158'583'647 }; // the MAX value if a 4-byte signed int
x = x + 1;               // integer overflow
// output: 2158583647, then -2158583648
```
Two things are wrong. What are they?

> [!success]- Answer
> 1. The max 4-byte signed int is **2'147'483'647** (2³¹ − 1). 2'158'583'647 doesn't fit, and `int x{...}` with it is a narrowing **compile error**.
> 2. Signed overflow is **undefined behavior**. Wrapping to the minimum is what you'll *often* see, but it isn't guaranteed: the optimizer may assume it never happens. Only *unsigned* arithmetic is defined to wrap (B6). Use `INT_MAX` / `std::numeric_limits<int>::max()` rather than typing the number.

**C2.** [[3.1 Comments, Whitespace, Formatting, Printing]], extraction step 3: *"If input buffer is not empty, operator `>>` waits for user to enter more data."* What's wrong?

> [!success]- Answer
> It's backwards: `>>` waits when the buffer **is empty** (after leading whitespace is discarded). If there's already data, it extracts immediately, which is exactly why leftovers like `abc` in B3 get consumed by the *next* read without any prompt.

**C3.** [[4.6 Anonymous Functions]], problem 2.2: *"inline -> assigns an int pointer to 'it'"*, followed by `std::cout << *it;`. What two corrections apply?

> [!success]- Answer
> 1. `it` is an **iterator** (`std::vector<int>::iterator`), not an `int*`. It behaves like a pointer (`*it`, `++it`), but it's its own type. That's what `auto` saved you from spelling.
> 2. `*it` without checking `it != v.end()` is UB if nothing matched (see B9).

**C4.** [[4.3 Functions, Parameters, Arguments, & Return Values]], inline requirement 3: two `inline int square` definitions with different bodies. Your note says *"There's no error here. The linker assumes the two identical and keeps one of them (which is unspecified)."* Which behavior category is this really?

> [!success]- Answer
> **Undefined behavior** (an ODR violation, "ill-formed, no diagnostic required"). It's not one of several *valid* outcomes the compiler may pick: the program is broken. In practice you often see one definition win, but different call sites might even get different inlined bodies. Compare with [[Unspecified & Implementation-Defined Behavior]].

**C5.** [[How C++ Works]]: *"`std::cout << "Hello World" << std::endl;` is the same as `std::count.print("Hello World").print(std::endl);`"*. What does the chain actually turn into?

> [!success]- Answer
> There's no `.print`. `<<` is an overloaded operator, i.e. a function call, and each call **returns the stream by reference**, which is what makes chaining work:
> ```cpp
> operator<<(std::cout, "Hello World").operator<<(std::endl);
> //         └── returns std::ostream&  ──┘ which the next << is called on
> ```
> Same idea as `Resource& operator=` returning `*this` in your [[Memory Management Lab]] so that `c = b = a` works.

**C6.** [[4.6 Anonymous Functions]], problem 2.3: the comment says `differentTypes(false, 11)` returns true *"because we return from the lambda with a non-zero value (19)"*. Check the arithmetic, then answer: is this lambda a good example of *needing* `-> bool`?

> [!success]- Answer
> `s = 11 + 11 = 22`, not 19. And yes, it needs the arrow: one `return` gives an `int`, the other a `bool`, so deduction fails without `-> bool`. With the arrow, `22` converts to `true`. (Note `a` is a global, which is why `[]` can see it without capturing.)

---

## Part D: Implementation

You write all the code. Use the loop: **understand → plan (plain English + 2–3 test inputs) → write the smallest piece that runs → grow it → look back.** Compile with `-Wall -Wextra` every few lines.

### D1. Finish `longestRun` (from our session)
Fix the bug in your loop condition and get it running from a `main` with at least 4 tests (including `{}` and `{5}`). Then deal with the `-Wsign-compare` warning: what are two ways to remove it, and which do you prefer?
- **Stretch:** change the signature to `int longestRun(const std::vector<int>& v)`. Why `const&`? (See B8.)

> [!tip]- Hint
> Warning fixes: make `i` a `std::size_t`, or loop with `std::ssize(v)` (C++20) / `static_cast<int>(v.size())`. Watch out: with `size_t i`, an expression like `i - 1` can wrap (B6), so your `i > 0` guard matters even more.

### D2. A safe `getPositiveInt()`
Write `int getPositiveInt()` that keeps prompting until the user types a positive whole number. It must survive `abc`, `-5`, `0` and `3.9`.
Tests to pass: `abc` → re-prompt · `-5` → re-prompt · `12` → returns 12.
- Builds on: [[3.1 Comments, Whitespace, Formatting, Printing]] (extraction failure), [[4.3 Functions, Parameters, Arguments, & Return Values]] (DRY, local not parameter).
- **Decide:** should `3.9` be rejected, or accepted as 3? Defend your choice.

> [!tip]- Hint (syntax bank)
> ```cpp
> std::cin.clear();                                                    // leave the failed state
> std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');  // throw away the rest of the line
> ```
> `<limits>` for `numeric_limits`. To reject `3.9`, check `std::cin.peek()` after extraction: what character is waiting?

### D3. Your first multi-file program
Make a temperature converter split across three files:
- `convert.h`: header guard + `namespace Convert` with declarations `double cToF(double c);` and `double fToC(double f);`
- `convert.cpp`: includes `convert.h`, defines both functions inside the namespace
- `main.cpp`: reads a value with your D2-style input handling, prints both conversions

Build with `g++ -Wall -Wextra main.cpp convert.cpp -o convert`.

Then **break it on purpose**, predict the error and stage each time, and run:
1. Remove the header guard and `#include "convert.h"` twice in `main.cpp`. (Does it break? Why or why not? Declarations vs definitions!)
2. Now move the *definition* of `cToF` into the header (no `inline`), keep the guard, and build again.
3. Add `inline` to it. What changes?
4. Leave out `convert.cpp` from the `g++` command.

> [!success]- Expected results
> 1. **Still compiles.** Repeating *declarations* is legal. Guards matter once a header contains definitions (types, inline functions).
> 2. **Linker error: multiple definition** of `Convert::cToF`. `main.cpp` and `convert.cpp` each get a copy. The guard can't help across TUs.
> 3. **Builds.** `inline` tells the linker identical definitions across TUs are fine.
> 4. **Linker error: undefined reference** to `fToC` (and to `cToF` if it's not inline in the header).

### D4. Pointers: chain of command
```cpp
struct Employee {
    std::string name;
    Employee* manager = nullptr;   // nullptr = top of the company
};
```
Write:
1. `std::string managerName(const Employee& e)`, which returns the manager's name or `"(none)"`.
2. `int levelsToTop(const Employee& e)`, which counts how many managers sit above `e`.
3. `void printChain(const Employee& e)` → `Dana -> Sam -> Lee`

Tests: build 3–4 employees in `main` and wire up their `manager` pointers by address.
- Builds on: [[Reference & Pointer Members]] (check the signpost, not the destination), [[Memory Management]].
- **Look back:** why is a pointer (and not a reference) the right member type here? What would go wrong if `Employee`s lived in a `std::vector<Employee>` that you `push_back` into *after* wiring the pointers?

> [!tip]- Hint
> 2 and 3 share one loop shape: `const Employee* current = &e; while (current) { ...; current = current->manager; }`. For the look-back question: when a vector grows, it moves its elements to new memory.

### D5. `Tracer` experiments (extend B8)
Using `Tracer` from B8, **predict first**, then run:
1. A function `Tracer make() { Tracer t; return t; }` called as `Tracer x = make();`
2. `std::vector<Tracer> v; v.push_back(Tracer{}); v.push_back(Tracer{});`. Count every line.
3. Add `std::optional<Tracer> o; o.emplace(); o.emplace();`. Compare with your lab's `emplace` results.

> [!success]- What you should see for 2 (g++)
> ```
> push1: ctor copy-ctor dtor
> push2: ctor copy-ctor copy-ctor dtor dtor
> ```
> On the second `push_back`, the vector **reallocates**: it copies the old element into new memory and destroys the old one. Because `Tracer` declared a copy constructor, it gets no implicit move constructor, so you see copies. Try adding `Tracer(Tracer&&) noexcept { std::cout << "move-ctor "; }` and rerun. For 1, you'll likely see *no* copy at all: look up "copy elision / NRVO".

### D6. Lambdas over a gradebook
```cpp
std::vector<int> scores{88, 92, 47, 100, 73, 59, 95};
```
Using `<algorithm>` and lambdas:
1. Count failing scores (< 60).
2. Check whether everyone scored at least 40.
3. Find the first score ≥ 90 and print it, handling the "none found" case safely.
4. Write a lambda `inRange(lo, hi)` that *returns a lambda*, so `std::count_if(..., inRange(70, 89))` counts the Bs. (You'll need captures: by value or by reference? Defend it with B5 and the `makeAdder` landmine.)
5. **Look back:** rewrite 1 as a plain `for` loop. Which do you find clearer, and when would you choose the loop?

### D7. Two pointers in C++ (interleaved)
Port your [[Two Pointers]] template to C++:
```cpp
std::optional<std::pair<int, int>> pairWithSum(const std::vector<int>& sorted, int target);
```
Return the two indices, or `std::nullopt`.
Tests: `{1,2,3,4,6}, 6` → `(1, 3)` · `{2,5,9,11}, 11` → `(0, 2)` · `{}, 5` → none · `{3}, 6` → none.
- Watch: `int right = sorted.size() - 1;` on an empty vector (B6!). Plan the setup line carefully.
- **Look back:** why is `std::optional` a better return type here than returning `{-1, -1}`? Connect it to the "what does nothing mean?" section of [[Reference & Pointer Members]].

---

## Part E: Mini-capstone (pulls it all together)

**Student Records**: a small multi-file program.
- `student.h/.cpp` in `namespace School`: an aggregate `struct Student { std::string name; int id; std::vector<int> scores; };`
- Create students with **designated initializers** (`.name = ..., .id = ...`).
- Functions (all `const&` parameters): `double average(const Student&)`, `std::optional<int> best(const Student&)` (empty if no scores), `int longestPassingStreak(const Student&)` (reuse your `longestRun` *idea*: consecutive scores ≥ 60).
- `main.cpp`: reads scores with `getPositiveInt()`-style validation, then prints a report.
- Use at least one stored lambda and one inline lambda, and explain your choice in a comment.

**Done means:** builds with zero warnings under `-Wall -Wextra`, handles a student with no scores, and you can say what every `const`, `&` and `{}` in your code is for.

---

## Review log
| Date | Part | Score / notes | Shaky on |
|---|---|---|---|
|  |  |  |  |

**Revisit cues:** in ~3 days, redo A and B cold · in ~1 week, D1–D4 from a blank file · in ~2 weeks, Part E.
