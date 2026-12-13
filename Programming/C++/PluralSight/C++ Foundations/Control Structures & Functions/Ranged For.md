```cpp
// add each number in our element to the total
int total = 0
array<int, 5> numbers{3, 7, -2, 8, 1};
for (auto const num : numbers)
{
	total += num;
}

// print the value of each number in our array + 1:
for (auto num : numbers)
{
	num++;
	println("Num is {0}", num);
}

// modify the value of each number in our array by + 1
for (auto& num )
```
`numbers`: process each element in the collection numbers
`num`: giving a name for each iteration
`auto`: let the compiler deduce `num` type
