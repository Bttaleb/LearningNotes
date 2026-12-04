---
type: definition
aliases: []
source: ""
description: ""
---
## Encapsulation
What if we wanted to make a class (blueprint/template used to create objects) to represent an inventory system
- the inventory holds items
- every new item is an *object*
- *objects* need attributes
```java
public class Item {
	private String name;
	private int quantity;
}
```
private vs. public:
private - cannot be accessed outside the specified
public - can be accessess 