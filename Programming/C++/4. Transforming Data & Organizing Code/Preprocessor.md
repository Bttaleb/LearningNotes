When this runs, it looks for *preprocessor directives* which are instructions that start with `#` symbol and end with a newline NOT semicolon `;`
- Directives tell the preprocessor to perform certain text manip. tasks

Ex.
- `#include`
- `#define` -> can be used to create a **macro** (a rule that defines how input text is converted into replacement output text)
### Two types of macros:
- *function-like* (considered unsafe)
- *object-like* (defined in two ways)
	- `#define IDENTIFIER`
	- `#define IDENTIFIER substitution_text`
*object-like* with substitution text (try to avoid unless no viable alternative):
`#define MY_NAME "Alex"`
*object-like* without substitution text:
`#define USE_YEN`

### Conditional Compilation
Allows you to specify under what conditions something will or wont compile
- `#ifdef` -> has an identifier been previously defined via `#define`? 
	- If so, code between `#ifdef` & `#endif` is compiled; else, code is ignored
- `#ifndef` 
- `#endif`