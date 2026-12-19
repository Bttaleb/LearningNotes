---
tags:
  - architecture
  - state
  - debugging
source: "iOS C++ compiler project (Dec 2026)"
description: "Phase-by-phase path for building an on-device C++ compiler + debugger for iOS, with milestones and nudges (not answers)"
---
# iOS C++ Compiler — Roadmap

**Goal:** an iOS app where you type C++, press Run, see output, and step through it with a debugger.
**Core constraint:** iOS won't run machine code an app generates, so the app compiles to bytecode and runs it on its own [[Stack VM and step debugger|VM]].

**How to use this note:** each phase has a **goal**, a **milestone** (a test you can run to know you're done), **questions** to think about before coding, and a **nudge**: a worked example of a *similar* problem, like `struct Counter` was for the getter. Each nudge shows the shape, never your answer. Do the phases in order, one milestone at a time. Plan on paper before you type.

```
source text ──► [Lexer] ──► tokens ──► [Parser] ──► tree ──► [Codegen] ──► bytecode ──► [VM + debugger]
              Phase 3                 Phase 4               Phase 5                       Phases 0–2
```

---

## Phase 0 — Stack VM + step debugger ✅ (done)
`enum class Op`, `struct Instr`, `struct VM` with `step()`/`run()`, underflow and bounds checks, `dump()`, and a dump → wait → step loop.

---

## Phase 1 — Make the VM powerful enough to run real programs
**Goal:** the VM can do math, remember values, and make decisions.

**1a. More arithmetic:** `MUL`, `DIV`, `MOD`
- *Milestone:* `PUSH 7, PUSH 2, DIV, PRINT` prints `3`. `PUSH 1, PUSH 0, DIV` gives a clear error, not a crash.
- *Think:* which of these can fail at **run time** in a way `needs()` can't catch?
- *Nudge:* a vending machine checks "enough coins?" (like `needs()`), and it *also* checks "is the item in stock?" just before dispensing. Those are two different checks at two different moments.

**1b. Variables:** `STORE n` / `LOAD n`
- *Milestone:* a program stores 5 into slot 0, loads it twice, adds, and prints `10`.
- *Think:* where do variables live? Is the stack the right place, or does the VM need a second storage area? How many slots, and who decides?
- *Nudge:* a coat check. You hand over a coat and get ticket #3. Later, ticket #3 gets you *that* coat back. The ticket is just an index.

**1c. Jumps:** `JMP n`, `JZ n` (jump if the top of the stack is zero), comparisons `LT`, `EQ`
- *Milestone:* a program that prints 1 to 5 using a loop made of jumps.
- *Think:* right now `++pc` runs after *every* instruction. What breaks when an instruction sets `pc` itself? Which of your safety checks suddenly matters more?
- *Nudge:* "Choose Your Own Adventure" books. Normally you read the next page, but some pages say "turn to page 47." The reader still has to check that page 47 exists.

---

## Phase 2 — Make the VM trustworthy
**Goal:** bad bytecode is rejected *before* running, and errors point to a place a human understands.

- *Milestone:* a program with an impossible stack depth is rejected before the first instruction runs. Errors say `line 3`, not just `pc=7`.
- *Think:* can you work out how deep the stack will be at every `pc` *without running the program*? (Hint: `needs()` tells you what each op takes. What does each op *give back*?) How does `pc=7` turn into "line 3 of the user's code"?
- *Nudge:* LLDB turned `main.cpp:53` into a machine address using a **line table** that clang wrote with `-g`. Your compiler can write the same kind of table: `pc → source line`.

---

## Phase 3 — Lexer: text → tokens
**Goal:** turn `print 8 - 7;` into a list like `[PRINT] [NUMBER 8] [MINUS] [NUMBER 7] [SEMICOLON]`.

- *Milestone:* the lexer prints the token list for any line of your tiny language and reports `unexpected character '@' at line 1, col 7`.
- *Think:* what *kinds* of tokens exist (keywords, numbers, symbols, names)? How do you know where a number ends? What about spaces? How do you tell the keyword `print` apart from a variable called `printer`?
- *Nudge:* splitting a sentence into words. You walk character by character, and a "word" keeps growing while the characters are letters, then ends at a space or punctuation. Your [[dfa]] and [[dfa-implementation]] notes are exactly this: a state machine reading one character at a time.
- *Before coding:* by hand, write the bytecode for `print 8 - 7;`. That's the whole compiler's job, done by you.

---

## Phase 4 — Parser: tokens → tree
**Goal:** understand structure and precedence, so `print 2 + 3 * 4;` means `2 + (3 * 4)`.

- *Milestone:* the parser builds a tree and prints it, like `(+ 2 (* 3 4))`, and reports `expected ';' at line 2`.
- *Think:* why can't you just read the tokens left to right? What should a tree node look like as a `struct`? (Hint: some nodes are numbers, and some are an operator with two children.)
- *Nudge:* a family tree. Each person has a name and *pointers to* their children, and you print it by visiting a person, then their kids. Your [[context-free-languages]] notes describe grammars, and a **recursive-descent parser** is a grammar where each rule becomes one function.

---

## Phase 5 — Codegen: tree → bytecode
**Goal:** connect the front end to your VM, so typed text actually runs.

- *Milestone:* `print 2 + 3 * 4;` → lexer → parser → codegen → VM prints `14`.
- *Think:* in what order must you visit the tree so that `PUSH`es come *before* the operator that uses them?
- *Nudge:* Reverse Polish Notation. `2 3 4 * +` is the same as `2 + 3 * 4`, and it's the order a calculator with a stack wants. What tree walk produces it?

---

## Phase 6 — Grow the language toward a C++ subset
**Goal:** `int` variables, `if`, `while`, and functions with parameters and `return`.

- *Milestone:* a recursive `int fib(int n)` compiles and prints `fib(10) = 55`.
- *Think:* when `fib` calls itself, both calls have their own `n`. Where does each one's `n` live? What does the VM need to remember so `RET` knows where to go back to?
- *Nudge:* a stack of sticky notes for errands. Starting a sub-errand puts a new note on top ("I was in the middle of step 4"), and finishing it peels the note off. Your OS notes on the **call stack** describe the same thing in hardware.

---

## Phase 7 — A real debugger
**Goal:** breakpoints, stepping by source line, and viewing variables by name.

- *Milestone:* set a breakpoint on line 4, run, stop there, view `n = 3`, step over a function call, continue.
- *Think:* how is a VM breakpoint different from LLDB's trap-instruction trick? What's "step over" in terms of call depth? How does slot 2 become the name `n` on screen?
- *Nudge:* a museum audio guide. You press a number and it jumps to that exhibit's commentary. A breakpoint is just "pause when pc reaches one of these numbers."

---

## Phase 8 — The iOS app
**Goal:** SwiftUI app with an editor, a Run button, output, and a debugger panel (pc, line, stack, variables).

- *Milestone:* on an iPhone, type the `fib` program, run it, and step through it.
- *Think:* how does Swift call your C++ VM? (Search: Swift–C++ interoperability.) What happens to the UI if the user writes `while (1) {}`? Where should the VM run, and how do you stop it?
- *Nudge:* a kitchen with a waiter. The waiter (UI thread) never cooks, only takes orders and serves. The cook (a background thread) does the slow work and can be told "stop, order cancelled."

---

## Phase 9 — Real C++ (the endgame)
**Goal:** support actual C++, not just your subset.

- The practical route for a shippable app is real **clang compiled to WebAssembly**, with the user's code compiled to Wasm and run inside a `WKWebView`. Apple's WebKit is allowed to run Wasm fast.
- *Think:* WebAssembly is a **stack machine**, just like yours. Which of your VM ideas map directly onto it? What does your own compiler teach you that makes this route understandable instead of magic?
- *Nudge:* learning to build a go-kart engine before buying a car engine. You won't build the car engine yourself, but you'll know what every part does and how to debug it.

---

## Links
[[How C++ Works]] · [[Stack VM and step debugger]] · [[dfa]] · [[context-free-languages]] · [[pushdown-automata]] · [[Weight and Spring Simulation]]
