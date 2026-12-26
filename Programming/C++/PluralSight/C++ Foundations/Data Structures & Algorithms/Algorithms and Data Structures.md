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

