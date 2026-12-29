### Why Arrays
Assume we are receiving data from a gauge every 5 seconds

| Time     | Reading |
| -------- | ------- |
| 06:12:00 | 1       |
| 06:12:05 | 4       |
| 06:12:10 | 3       |
| 06:12:15 | 6       |
How do we store this data in an application?
- We can store it in a `struct`
```cpp
struct Reading {              // The gauge reading structure
	DateTime time;
	int value;
};
Reading r1 = Gauge.Read();     // Read the gauge data into a variable
Thread.sleep(5000);            // Wait 5 seconds
Reading r2 = Gauge.Read();     // Repeat and wait process
Thread.sleep(5000);
Reading r3 = Gauge.Read();
Thread.sleep(5000);
...
```

### Properties of Arrays
- Can contain multiple instances of a type
- Uses numeric indexing [0, 1, 2, ...]
- Can access individual items
- Static or dynamically sized (# of items in array can be decided at compile OR runtime)
> What if we had a program that that reads an hour's worth of gauge readings?
- At a read of every 5 seconds, there's 720 potential gauge readings, so we can make a statically sized array of 720 items
> What if we allow the user to change the time between readings? (From 5 seconds to 1 second)
- We need 5 times more array entries
- Since we wont know until runtime how many seconds we're waiting between readings, we used dynamic sizing
Once the array is created, it's a fixed size and cannot be changed

### Array Syntax
**Adding Data to an Array**
```cpp
// Array is on left hand side of expression*
Reading[] readings = new Reading[5]; // Creating an array of 5 readings
readings[0] = Gauge.Read();          // Accessing zeroth index, adding a reading to it
readings[1] = Gauge.Read();
readings[2] = Gauge.Read();
...
Reading r = readings[2];
```
**Accessing Array Data**
```cpp
// Array is on right hand side of expression*
Reading r = readings[2]; // Reading into our variable r, the third readings in our array
// Access each reading in the array
for (int i = 0; i < 5; ++i) {
	Reading r = readings[i];
}
```
**Updating Array Values**
```cpp
readings[2] = Gauge.Read();
```

### Asymptotic Analysis of Algorithms
> When discussing 'asymptotic' we're talking about *resources*. Resources can be:
> - Operations => number of times we need to perform some operations
> - Memory => how much memory is consumed by the algorithms
> - Others => network transfer, compression rations, disk usage

What can we consider as an *operation*?
```cpp
// Searching an array of characters for the value 'G'
// Starting at index 0, comparing each array index with the value 'G'
char[] letters = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
int index = 0;
while (letters[index] != 'G') {
	index++;
}
// Regardless of whether the value 'G' was found, our length of the array 'n' defines the maximum number of operations that could have been performed, had we not found the value 'G'
```
