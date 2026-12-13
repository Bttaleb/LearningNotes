### Ranged For
```cpp
// add each number in our element to the total
int total = 0
array<int, 5> numbers{3, 7, -2, 8, 1};
for (auto const num : numbers)
{
	total += num;
}

// print the value of each number in our array + 1 (array unchanged)
for (auto num : numbers)
{
	num++;
	println("Num is {0}", num);
}

// modify/change the value of each number in our array by + 1 (array modified)
for (auto& num : numbers)
{
	num++;
	println("Num is {0}", num);
}
```
`numbers`: an existing collection
`num`: element name
`auto`: element type

### While
I don't have a collection to go through, I want to continue running as long as a particular condition holds true (reading a file not knowing how many lines it contains)
```cpp
int stopVal = -99;
int total = 0;
int number;
println("Enter a number to total, {0} to stop", stopValue);
cin >> number;
while (number != stopVal)
{
	total += number;
	println("Enter another integer to total, {0} to stop", stopValue)
	cin >> number;
}
```
- the body of the loop needs to change the values involved in our condition (changing number)