---
type: definition
aliases: []
source: ""
description: ""
---
## **OOP**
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
```js
import java.util.ArrayList;

public class Inventory {
	private ArrayList<Item> items; // declaration/creation of ArrayList
	
	public Inventory() { // constructor
		items = new ArrayList<>(); // assigning value of new empty ArrayList to items
	}
	
	public void addItem(Item item) { // method to add item to inventory
		items.add(item);
	}
	
	public void displayInventory() {
		for (Item item : items) {
			System.out.println("Item: " + item.getItem() + "Quantity: " + item.getQuantity());
		}
	}
}
```
What's an ArrayList?
- a collection (specialized subset of non-primitive data types)

### Primitive vs Non-primitive data types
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

How do we use these classes in our program?
```js
public class Main() {
	public static void main(String[] args) {
		
		// Create an Inventory object called inventory by initializing a new inventory (constructor)
		Inventory inventory = new Inventory()
		Item item1 = new Item("Apples", 20);
		Item item2 = new Item("Sword", 1);
		
		inventory.displayInventory();
	}
}
```
## Inheritance
```js
// Fruit is the subclass to the superclass Item
public class Fruit extends Item {
	// no need to initialize name and quantity (because inheritance)
	private String type;
	
	public Fruit(String type, String name, int quantity) {
		super(name, quantity); // assigning being passed in by params. from super class
		this.type = type;
	}
}

// main.js
	Fruit fruit = new Fruit("Fuji", "Apple", 20);
	inventory.addItem(fruit);
```

## SOLID
**S**ingle Responsibility Principle
"A class should have one, and only one, responsibility and reason to change"
```js
public class Video {
	private String title;
	private int time;
	private int likes;
	private int views;
	
	// method 1: calculate total hours video was played
	public double getNumberOfHoursPlayed() { 
		return (time / 3600.0) * views; 
		// deals only with & directly with it's fields
	}
	
	// method 2: open a connection to, and save video to database
	public void persist() throws SQLException {
		String url = "someurl//localhost:3666";
		Connection conn = DriverManager.getConnection(url, "root", "");
		Statement stmt = conn.createStatement();
		String sql = "INSERT INTO Video (Title, Time, Likes, Views) Values (" +               title + "," + time + "," + likes + "," + views + ",");
		stmt.executeUpdate(sql);
	} // this code deals with more than just the Video class' fields
	// so we should move it to a separate class that handles data queries such          as uploads
}
```
New Version
```js
public class Video {
public class Video {
	private String title;
	private int time;
	private int likes;
	private int views;
	public double getNumberOfHoursPlayed() { // a video knows how many hours its                                                  been played
		return (time / 3600.0) * views; 
	}
}
public class UploadVideo { // video shouldn't know how it's uploaded to the db
	public void persist() throws SQLException {
		String url = "someurl//localhost:3666";
		Connection conn = DriverManager.getConnection(url, "root", "");
		Statement stmt = conn.createStatement();
		String sql = "INSERT INTO Video (Title, Time, Likes, Views) Values (" +               title + "," + time + "," + likes + "," + views + ",");
		stmt.executeUpdate(sql);
	}
}
```
In this way, we've separated the Video class from what a video is responsible for and what is done with videos
We can also decide to extract the `url` and `conn` objects to a separate class that defines a connection for other purposes

**O**pen Closed Principle
A class should be open for extension, but closed for modification
- be able to extend a classes behavior without being able to modify it
```js
public class Video {
	private String title;
	private int time;
	private int likes;
	private int views;
	public double getNumberOfHoursPlayed() {
		return (time / 3600.0) * views; 
	}
	enum Category {
		GAMING, EDUCATIONAL, ENTERTAINMENT;
	}
}
```

If we wanted to be able to calculate a video's earnings based on it's respective category, we'd CREATE a class solely to do so
```cpp
public class EarningCalculator {
	public double calculateEarnings(Video video) {
		return switch (video.getCategory()) {
			case EDUCATIONAL -> calculateEducationalEarnings(video);
			case GAMING -> calculateGamingEarnings(video);
			case ENTERTAINMENT -> calculateEntertainmentEarnings(video);
			// what if we later wanted to add a sports category? we'd have to                   come back and always change the code, hence open for extension,                  closed for modification
		};
	}
	private double calculateEducationalEarnings(Video video) {
		return video.getLikes() * 0.013 + video.getViews() * 0.013;
	}
	private double calculateGamingEarnings(Video video) {
		return video.getLikes() * 0.012 + video.getViews() * 0.012;
	}
	private double calculateEntertainmentEarnings(Video video) {
		return video.getLikes() * 0.011 + video.getViews() * 0.011;
	}
}
```

The comment suggest that instead of using this approach, we should just create a class for each (new) category, instead of one master class for all categories.
- inherently *decoupling* the caller from the calculator classes
```cpp
public class EducationalEarningsCalculator implements IEarningsCalculator {
	@Override
	public double calculateEarnings(Video video) {
		return video.getLikes() * 0.013 + video.getViews() * 0.013;
	}
}
public class GamingEarningsCalculator implements IEarningsCalculator {
	@Override
	public double calculateEarnings(Video video) {
		return video.getLikes() * 0.012 + video.getViews() * 0.012;
	}
}
public class EntertainmentEarningsCalculator implements IEarningsCalculator {
	@Override
	public double calculateEarnings(Video video) {
		return video.getLikes() * 0.011 + video.getViews() * 0.011;
	}
}
public interface IEarningsCalculator {
	double calculateEarnings(Video video);
}
```
We declare an interface to define a *shared contract* for calculating video earnings.
- each category now encapsulates its own payout logic in a separate class
- classes are now CLOSED for modification but OPEN for extension

**L**iskov Substitution Principle
"Subtypes should be replaceable by their base types"
- think twice before using inheritance (shouldn't be extended based off the fact that they share something in common)
```js
public class Video {
	//...
	public double getNumberOfViews(Video video) {
		return (time / 3600) * views;
	}
	public void playRandomAd() throws Exception {
		//play an add
	}
```
What if we had a "premium video" where we don't want to throw an ad?
We define a NEW class `VideoManager`, where every video is managed by 