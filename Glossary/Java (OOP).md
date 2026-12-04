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
private vs. public (access modifiers):
private - only accessed by functions inside the same class (protection/encapsulation)
public - can be accessed by any part of the program (interface for code interaction)

"getter" methods allow for access and modification of private attributes (encapsulation)
```java
public String getName(){
	return name;
}
public int getQuantity() {
	return quantity;
}
```

How do we create an object using our `Item` blueprint?
- use of special method
```java
public Item(String name, int quantity) {
	this.name = name;
	this.quantity = quantity;
	// "this" allows java to share the same name in it's parameters as the ones that describe the attributes
}
```

Now we need a way to store those items, through an "inventory"
```java
import java.util.ArrayList;

public class Inventory {
	private ArrayList<Item> items; // declaration/creation of ArrayList
	
	public Inventory() { // constructor
		items = new ArrayList<>(); // assigning value of new empty ArrayList to items
	}
	
	public void addItem(Item item) { // method
		items.add(item);
	}
}
```
What's an ArrayList?
- a collection (specialized subset of non-primitive data types)

## Primitive vs Non-primitive data types
Primitive - store simple, single values in direct memory

| Whole Numbers | Decimal Numbers | Single Character | True/False |
| ------------- | --------------- | ---------------- | ---------- |
| byte          | float           | char             | boolean    |
| short         | double          |                  |            |
| int           |                 |                  |            |
| long          |                 |                  |            |

Non-primitive - store memory addresses that point to complex objects (in the heap)
- `String`
- Arrays(`int[]`)
- Classes
- Interfaces
- `ArrayList` - CAN store object, and are dynamically resizable