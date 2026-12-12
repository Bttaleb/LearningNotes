1. **Ask for a resource that isn't there.** Make a `Person Bob;` without calling `CreateResource`, and print his resource name. Then look at Bob.pResource in the debugger. *Predict*: what prints, and what does `Has Value` say?
- Nothing will print, `Bob` doesn't have a resource so `Has Value` will be false

2. **Give a resource back**. Write `void RemoveResource()` and `bool HasResource() const` for `Person`. An `optional` has `.reset()` and `.hasValue()`. *Predict*: if Kate2 is a copy of Kate and you remove Kate's does Kate2 still have hers?
- Yes Kate2 will still have her resource because Kate2 is a copy construction of Kate

3. **Make the copies visible**. In `Resource`, add a destructor, a copy constructor and a copy assignment operator that each print a message. The two copy functions must still copy `name`
- 