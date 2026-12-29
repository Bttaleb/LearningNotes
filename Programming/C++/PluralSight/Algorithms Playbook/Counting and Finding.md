> Finding particular elements within a collection or counting how many times an element in a collection occurs

## Counting Values
### Count

*Raw Loop*
```cpp
// count how many entries
// have the target value (2)
int twos = 0;
int const target = 2;
for (size_t i = 0; i < v.size(); ++i)
{
	if (v[i] == target)
	{
		twos++;	
	}
}
```
*Three One-Liners*
```cpp
int const target = 2;
int twos = count(v.begin(), v.end(), target);
// or:
int twos = count(begin(v), end(v), target);
// or:
int twos = std::ranges::count(v, target);
```

### Count If
> Counting elements that meet a condition
- use a lambda
*Raw Loop*
```cpp
int odds = 0;
for (auto elem : v)
{
	if (elem % 2 != 0) { odds++; }
}
```
*One Function Call*
```cpp
auto odds = count_if(begin(v), end(v), 
					[](auto elem) { return elem % 2 != 0; });
// or:
auto odds = std::ranges::count_if(v, 
					[](auto elem) { return elem % 2 != 0; });
```