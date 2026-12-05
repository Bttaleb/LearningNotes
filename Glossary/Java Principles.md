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
### **S**ingle Responsibility Principle
"A class should have one, and only one, responsibility and reason to change"
```java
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
	
	// method 2: open a connection, and save video to database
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
```java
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
In this way, we've separated the responsibility of the Video class by having one that represents what a video is responsible for, and one for the operation that handles uploads
We can also decide to extract the `url` and `conn` objects to a separate class that defines a connection for other purposes

### **O**pen Closed Principle
A class should be open for extension, but closed for modification
- be able to extend a classes behavior without being able to modify it
```java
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
```java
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
```java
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

### **L**iskov Substitution Principle
"Subtypes should be replaceable by their base types"
- any code that expects a base type must still work properly when handed a subtype instead without breaking behavior or needing special-case checks
- think twice before using inheritance (shouldn't be extended based off the fact that they share something in common)
```java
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
The naive approach might be to create a `PremiumVideo` class that `Extends` our `Video` class. This class might have a `premiumId`. In this class we would `@Override` our `playRandomAd()` method to throw a different `Exception`
```java
public class PremiumVideo Extends Video {
	private int premiumId;
	@Override
	public void playRandomAd() throws Exception {
		throw new Exception("No Ads during Premium Videos");
	}
}
```
The problem with this approach is that if we were trying to access a premium video within a list of videos, our new exception being thrown might cause our application to crash


Instead we can *refactor* our code to use **composition** as the Liskov principle suggest. 
We define a NEW class `VideoManager`, where all the logic we need is stored within
- classes can now "cherry pick" the behaviors they need
```java
public class VideoManager {
	private String title;
	//...
	private int Views;
	
	public double getNumberOfHours() {
		return (time / 3600) * views;
	}
	public void playRandomAd() {
	// play ad
	}
}
public class Video {
	private VideoManager manager;
	public double getNumberOfHoursPlayed() {
		return manager.getNumberOfHours();
	}
	public void playRandomAd() {
		manager.playRandomAd();
	}
}
public class PremiumVideo {
	private int premiumId;
	private VideoManager manager;
	public double getNumberOfHoursPlayed() {
		return manager.getNumberOfHours();
	}
}
```

### **I**nterface Segregation Principle
"Many specific interfaces are better than a general interface"
- interfaces having many behaviors are difficult to maintain and evolve

```java
public class Video
	implements IVideoActions, IAdsActions {
	@Override
	public double getNumberofHoursPlayed() {
		...
	}
	@Override
	public void playRandomAd() {
		...
	}
}
public class PremiumVideo
	implements IVideoActions {
	@Override
	public double getNumberOfHoursPlayed() {
		...
	}
}
// where our classes use...
public interface IVideoActions {
	double getNumberOfHoursPlayed();
}
public interface IAdsActions {
	void playRandomAd();
}
```

### **D**ependency Inversion Principle
"We must depends on abstractions and not concrete classes"
- your main code should rely on a general rulebook (an interface) rather than a specific tool (a concrete class)
```java
public class Service {
	private EarningCalculator calculator;
	public Service(EarninCalculator calculator)
}
// 1. The Rulebook (interface)
// Create an interface that just defines the requires method, no math
public interface EarningsCalculator {
	double calculateEarnings(Video video);
}
// 2. Specific Tools (Concrete Classes)
// Next, create different classes that follow that rulebook in their own way
public class AdCalculator implements EarningCalculator {
	public double calculateEarnings(Video video) {
		return video.getViews() * 0.01; // math for ad revenue
	}
	
}
public class SponsorCalculator implements EarningCalculator {
	public double calculateEarnings(Video video) {
		return 500.00; // flat rate for sponsored video
	}
}
// 3. Plug them into Service
// Use AdCalculator
Service adService = new Service(new AdService());
adService.calculateEarnings(myVideo); // Runs AdCalculator's math
// Switch to SponsorCalculator without touching Service's code
Service sponsorService = new Service(new SponsorService());
sponsorService.calculateEarnings(myVideo);
```

### Thinking in abstractions
Start by describing *what* you code needs to *do* (verb/capability) rather than *how* it does it or *what* object it uses (concrete noun)
- mental shift from "building a specific machine" to "designing the electrical outlet" that any compatible machine can plug into

1. Design from the caller outward (Consumer-First)
	Instead of creating a class first & figuring out what to call it, write the calling code first as if helper already exists
	- **Concrete thinking**: "I need to create a `StripePaymentProcessor` object and call `chargeCreditCard()`
	- **Abstract Thinking**: "Inside my checkout method, I just need something the can `processPayment(amount)`. I don't care yet whether its Stripe, Paypal, or a fake test double"
	- **Result**: The method signature you wish you had *becomes* your interface (`PaymentGateway`)
2. Swap Test
	Whenever writing a class or method, ask: "what if tomorrow i had to replace this with a completely different tool, or test it without touching the internet/database?"
	- If code talks directly to MySQL databse, swapping to PostgreSQL requires rewriting logic
	- if you put `PayoutRespository` or `VideoStorage` interface in between, swapping implementation becomes a one-line change
3. Group by Role/Capability, not Category
	Beginners create abstractions based on real-world taxonomy (`Animal` or `Vehicle`), which leads to Liskov Subsitution traps (`Penguin` inheriting `fly()` from `Bird`). Instead, group things by what they can **do** for a specific caller