---
type: definition
aliases: []
source: ""
description: ""
---
## **OOP** (EIPA)
Lets use an online pizza application for this example, our app needs to:
- remember what customers ordered
- calculate total
- process payment
- track order's status
As more customers start using the app, tracking gets more complicated (more info & behavior to manage)
**OOP** helps us organize all this data without turning the application into a mess

Let's start with the order itself:
Order # 1401 might include
- items: cheese pizza, cola
- quantities: 2, 1
- total price: $33.0
- payment status: unpaid

To be able to keep order detail separate without having one order affecting another, we'll group related information and operations that work with it into *one* unit; an **object**

sams_order object might look like:

| state            | behavior            |
| ---------------- | ------------------- |
| `items`          | `add_item()`        |
| `quantities`     | `calculate_total()` |
| `total`          | `cancel()`          |
| `payment_status` |                     |

the information (state) an object holds includes:
- properties, fields, or attributes
the operations (behavior) it provides are called:
- methods

Our order object holds the details of a customer's order, but we can't define a completely different structure every time a customer places an order. What should we do?
- create the form once, fill out a new copy every time a customer orders
This *reusable* descriptions is called a class
- defines the structure and behavior objects of type can have
Our order class describes what our order should contain & what operations it should support
```mermaid
flowchart LR
    subgraph Receipt["BERRY'S PIZZA — Sam's order"]
        direction TB
        R1["ITEMS: Cheese, Cola"]
        R2["QTY: 2, 1"]
        R3["TOTAL: $33.00"]
        R4["PAYMENT: unpaid"]
    end

    subgraph Object["sams_order"]
        direction TB
        subgraph State["STATE (properties)"]
            direction TB
            S1(["items"])
            S2(["quantities"])
            S3(["total"])
            S4(["payment_status"])
        end

        subgraph Behavior["BEHAVIOR"]
            direction TB
            B1(["add_item()"])
            B2(["calculate_total()"])
            B3(["cancel()"])
        end
    end

    Receipt --> Object

    %% Custom Colors to match the image
    style Receipt fill:#ffffff,stroke:#e53935,stroke-width:2px,color:#111111
    style Object fill:#ffffff,stroke:#00897b,stroke-width:2px,color:#00695c
    style State fill:#e0f2f1,stroke:#80cbc4,color:#00695c
    style Behavior fill:#ede7f6,stroke:#b39ddb,color:#4527a0
```
The class is the *template*, each object is an individual instance created from it

We can use an *initialization mechanism* to fill our a **new** order's starting information. This is so we can initialize our new object's state
	**insight**: the class defines how our new order object is setup so we don't have to repeat that logic every time (consistent way to create orders)

### Encapsulation
Our *menu screen*, *checkout*, *order history*, *discounts* all work with the same order objects (**BAD**)
**Problem**: Our design makes mistakes too easy to introduce (bug: discounts might end up setting payment status to "paid" before customer actually pays) 
**Solution**: We need the order to control the rules governing its own state
- instead of letting other parts of the app change its payment status freely; the order should *provide* the operation that handles the transition to `paid`, which only succeeds after the payment system confirms a customer `paid`
```java
public class Order {
	private String paymentStatus = "unpaid";
	private List<Integer> quantities = new ArrayList<>();
	// method 1: instead of letting outside code reach in a overwrite order.paymentStatus = "paid", Order class owns the rule that validates the state
	public void markPaid(boolean confirmed) {
		if (confirmed) {
			this.paymentStatus = "paid";
		}
	}
	public void setQuantity(int i, int qty) {
		if (qty > )
	}
}
```

This is called **encapsulation**, where it groups data with the behavior that manages it; while controlling how an objects state can be accessed or changed
Encapsulation IS NOT a *security wall*, but helps structure our code and enforce rules

### Inheritance
Returning to the menu, our pizza shop now sells Pepperoni, Veggie, Drinks, Desserts, etc.
- every item has a name, price, and its own characteristics
Pizzas: size and toppings
Drinks: volume
Desserts: details
**Problem**: We end up creating many classes with repeating details (`price`, `name`, `display()`)
**Solution**: We can group these items on our menu in a class, `MenuItems`, that share the same general information (`price`, `name`, `display()`), then create more specific classes that build on it `Pizza(MenuItem)` -> [size, toppings], `Drink(MenuItem)` -> [volume], `Dessert(MenuItem)` -> [details]
Ask yourself "Is this thing a *kind of* that thing?": A `pizza` is a *kind of* `MenuItem`

### Composition (not a part of the 4 pillars)
We want to be able to offer a family combo of `n` items at a discounted price
A family combo IS NOT a *kind of* pizza, or drink, but a combination of different items
"What *parts or capabilities does it have*" lets us know that a combo meal SHOULD NOT inherit from menu item, but create a combo object instead that contains the individual items
```java
public abstract class MenuItem { // Base class (or interface)
	public String name;
	public int price;
}
public class Pizza Extends MenuItem { // Single item IS-A menuItem
	@Override
	public double calculatePrice() { return 12.00; }
	@Override
	public void display() { System.out.println("Large") };
}
// Combo IS-A MenuItem, and HAS-A pizza, drinks, and side
public class Combo Extends MenuItem {
	private Pizza pizza;
	private Drink drink1;
	private Drink drink2;
	private Side side;
	public Combo(Pizza pizza, Drink drink1, Drink drink2, Side side) {
		this.pizza = pizza;
		this.drink1 = drink1;
		this.drink2 = drink2
		this.side = side;
	}
	@Override
	public double calculatePrice() {
		return (pizza.calculatePrice() + drink1.calculatePrice() + drink2.calculatePrice() + side.calculatePrice()) * 0.90; // sum & apply discount
	}
}
```
Building a larger object by combining other objects that have their own responsibilities
	**Insight**: *Inheritance* describes an "IS-A" relationship: a pizza IS-A MenuItem. *Composition* describes a "HAS-A" relationship: a pizza "HAS-A" price, name, etc.

### Polymorphism
"Same operation, different behavior"
We want to print a receipt of the customers total
The naive approach is to check the item's type then apply a specific pricing rule, but what if we have multiple different bottled drinks, meal deals, or seasonal items?
**Problem**: every new type means another new condition to add to the receipt, the app keeps growing and the same logic becomes harder to maintain
**Solution**: Have the receipt ask each item for its price, and each item calculates its own price in accordance to their rules

| Receipt       | `calculate_price`              |
| ------------- | ------------------------------ |
| Pepperoni (L) | Size Rule<br>L -> $17          |
| Cola 500 ml   | Volume Rule<br>500 ml -> $3    |
| Family Combo  | Bundle Rule<br>$45 - $6 -> $39 |
| Total         | $59                            |
The receipt doesn't need to understand every calculation, only that each item PROVIDES each operation it needs

### Abstraction
Exposes the essential operations another part of the app needs, while hiding unnecessary implementation details
Moving onto checkout, we might have different ways to complete a payment:
- credit card -> chip + pin -> payment gateway
- digital wallet -> face id -> wallet provider
- new provider -> ??? (maybe bank withdrawal)
The order class SHOULD NOT know about the order, every new payment provider would cause changes to the order logic
What does every order know? -> Request a payment for a particular amount, find out if payment succeeded
What does it NOT need to know? -> every step the payment provider performs behind the scenes
An **interface** provides with a way to express this expectation
- a set of operations a class agrees to provide (contract)
```mermaid
classDiagram
    direction TB

    class PaymentMethod {
        <<interface>>
        +process_payment(amount)
    }

    note for PaymentMethod "A CONTRACT"

    class CardPayment {
        +process_payment(amount)
    }

    class WalletPayment {
        +process_payment(amount)
    }

    PaymentMethod <|.. CardPayment : implements
    PaymentMethod <|.. WalletPayment : implements

```
A contract might look like:
```java
interface PaymentMethod {
	boolean processPayment(double amount);
}
```

**Abstract** classes (`MenuItem`) are *incomplete* blueprints that cannot be turned into an object on its own, while a **concrete** class (`Pizza`, `Drink`) is a *finished* blueprint that you can use to create actual objects
They provide a **shared foundation** that can contain working methods (`display()`) and shared data (`name`, `price`), requiring subclasses to perform specific operations (`calculatePrice()`)
```java
abstract class MenuItem {
	String name; double price;
	// working method: already complete, inherited as-as by all subclasses
	public void display() { System.out.println(name + "-$" +calculatePrice()); }
	// abstract method: incomplete, MUST be defined by each subclass
	abstract double calculatePrice();
}
class Pizza Extends MenuItem {
	// define a fixed list of choices called Size:
	// c1: SMALL(extra = 0), c2: MEDIUM(extra = 2), c3: LARGE(extra = 5)
	enum Size { SMALL(0.0), MEDIUM(2.0), LARGE(5.0); 
	// each choice stores: a permanent number called "extra"
		final double extra;
		// when a choice is created above: save its given number into "extra"
		Size(double extra) { this.extra = extra; }
	}
	Size size;
	public double calculatePrice() { return price + size.extra; }
}
```

## Key Distinctions
### Encapsulation vs Abstraction
**Encapsulation**: controls how an objects state is accessed or changed
`payment_status`
- `mark_paid()` <font color="#00b050">allowed</font>
- `status = "paid"` <font color="#ff0000">blocked</font>
**Abstractions**: exposes the operations we need, while hiding how the work is done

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
"We must depend on abstractions and not concrete classes"
- your main code should rely on a general rulebook (an interface) rather than a specific tool (a concrete class)
```java
public class Service {
	private EarningCalculator calculator;
	public Service(EarninCalculator calculator)
}
// 1. The Rulebook (interface)
// Create an interface that just defines the required method, no math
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
Start by describing *what* your code needs to *do* (verb/capability) rather than *how* it does it or *what* object it uses (concrete noun)
- mental shift from "building a specific machine" to "designing the electrical outlet" that any compatible machine can plug into

1. Design from the caller outward (Consumer-First)
	Instead of creating a class first & figuring out what to call it, write the calling code first as if helper already exists
	- **Concrete thinking**: "I need to create a `StripePaymentProcessor` object and call `chargeCreditCard()`
	- **Abstract Thinking**: "Inside my checkout method, I just need something the can `processPayment(amount)`. I don't care yet whether its Stripe, Paypal, or a fake test double"
	- **Result**: The method signature you wish you had *becomes* your interface (`PaymentGateway`)
2. Swap Test
	Whenever writing a class or method, ask: "what if tomorrow i had to replace this with a completely different tool, or test it without touching the internet/database?"
	- If code talks directly to MySQL database, swapping to PostgreSQL requires rewriting logic
	- if you put `PayoutRespository` or `VideoStorage` interface in between, swapping implementation becomes a one-line change
3. Group by Role/Capability, not Category
   Instead of grouping by real-world taxonomy (`Bird`), group by what a specific caller needs the object to **do** (`Flyable`):

   ```java
   interface Flyable { void fly(); }
   interface Swimmable { void swim(); }

   class Sparrow implements Flyable {
       public void fly() { /* soar */ }
   }

   class Penguin implements Swimmable {
       public void swim() { /* glide */ }
   }

   // Caller asks for the capability, not the category
   void launch(Flyable flyer) {
       flyer.fly(); // Safe: Penguin can't be passed here
   }
   ```

   Callers only request the exact contract they need, preventing subclasses from inheriting methods they have to fake or break.


