Unlike *undefined behavior*, this happens all the time. Both are normal, valid C++, but the outcome can vary between compilers.

## The three categories
An **implementation** is a specific compiler plus the standard library that comes with it.

| Category | What the standard says | Documented? | Example |
|---|---|---|---|
| **Undefined** | no rules at all, anything can happen | no | `arr[-1]`, signed `int` overflow, reading an uninitialized `int` (see [[3.4 Uninitialized Variables & Undefined Behavior]]) |
| **Unspecified** | one of several valid outcomes; the compiler picks | **no** (and it may change between builds) | the order operands are evaluated in `a + b` |
| **Implementation-defined** | one of several valid outcomes; the compiler picks | **yes**, and consistent for that compiler | `sizeof(int)`: usually `4`, on some platforms `2` |

- Undefined behavior is a **bug**. Never write it.
- Unspecified and implementation-defined behavior are **legal**. You use them constantly.

## "Using" vs. "relying on"
> Making use of unspecified / implementation-defined behavior is unavoidable, but relying on a specific outcome can be fatal.

- **Using:** every `a + b` evaluates its operands in *some* order, and every `int` has *some* size. You can't avoid this, and it's fine.
- **Relying:** your program is only correct if the compiler made **one particular** choice. It works when you test it, and breaks on another compiler or with other settings.

```cpp
int getA() { std::cout << "A"; return 1; }
int getB() { std::cout << "B"; return 2; }

int total = getA() + getB();
```
- `total` is `3` either way → **using**, which is safe
- the output is `AB` **or** `BA` → if correctness needs `AB`, that's **relying**, which is unsafe

## Why is evaluation order left unspecified?
It gives the compiler room to optimize. If `a` and `b` are function calls, evaluating `b` first might generate faster code (for example, depending on which values are already in CPU registers). The cost is that the programmer must not depend on the order.

## The fix: separate statements
A statement boundary (`;`) **guarantees** order. The order of operands inside a single expression doesn't.

```cpp
int a{ getA() };      // runs first  → prints "A"
int b{ getB() };      // runs second → prints "B"
int total{ a + b };   // reads two stored values, no side effects, so order doesn't matter
```
Always prints `AB`, on every compiler.

**Rule of thumb:** if two parts of one expression have **side effects** (printing, changing a variable, reading input), split them into separate statements.

## Implementation-defined: don't hard-code the assumption
```cpp
std::cout << sizeof(int) << '\n';   // usually 4, but not guaranteed
```
- Don't assume `int` is 4 bytes, for example when computing the maximum value or memory sizes by hand
- Ask the implementation instead: `sizeof(int)`, `INT_MAX` (`<climits>`), `std::numeric_limits<int>::max()` (`<limits>`)

## Mistakes I made
- Thought changing the **return values** would fix the print order. But the printing happens **when each function is called**, so only the order of the calls matters.
- Replaced the calls with their return values (`int a{ 1 };`). That stores the number but **never runs `getA()`**, so nothing is printed.

## Connections
- [[3.4 Uninitialized Variables & Undefined Behavior]]: the third category
- [[3.5 Literals, Operators, & Expressions]]: operands and side effects
- [[Most Vexing Parse]]: another case where the code "looks" like one thing and the compiler sees another
- Best practice it reinforces: **one statement, one job**, the same as "one variable, one meaning"

## Retrieval questions
1. Name the three categories. Which one must the compiler document?
2. What's the difference between *using* and *relying on* unspecified behavior? Give an example of each.
3. Why does C++ leave the evaluation order of `a + b` unspecified?
4. Rewrite `int total = getA() + getB();` so it always prints `AB`.
5. Why is `int total{ a + b };` safe even though its order is still unspecified?
