You want to loop through a collection and count how many meet a criteria?
- `count` for counting values or `count_if` for things that need a rule (> than a certain number)
You want to find the first element in a collection with a particular value?
- `find` for value, `find_if` for criteria
You want to create a copy of a collection that only has particular elements?
- `copy_if`

### Available Algorithms
**Counting and Finding**
>How many `k`'s in a string? Or, which entry in this vector has value `-2`?

**Sorting**
- "I have the right values - put them in a better order"
>Do you need to sort?
>Is a collection already sorted?

**Comparing and Accumulating**
- "I have have values, tell me a fact about them without touching"
- " I have many values, boil them down into one"
>Are two collections the same? 
>Add up all numbers in one collection?

**Copy and Moving**
>Copy part of one collection? Or just the elements that meet some rule
>Moving out of a collection and into another?

**Transforming**
- "Take input elements, apply a function to them, and write the output somewhere"
>Going through a whole collection and doing something to each element?

**Generating and Manipulating**
- "I have an empty/existing space - fill it with values"
- "I have values, change what they are or filter out the ones I don't want"
>Need to populate containers with new values or transform existing elements in place or into a new range?

#### Header to know about
- `<algorithm>`
- `<vector>`, `<array>`, `<list>`, `<stack>`, `<map>`, `<queue>`
- `<string>`
- `<iterator>`
- `<utility>`, `<tuple>`
- `<numeric>`