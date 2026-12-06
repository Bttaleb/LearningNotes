---
type: definition
aliases: [Object-Oriented Programming, OOP pillars, EIPA]
source: ""
description: "The four OOP pillars (encapsulation, inheritance, polymorphism, abstraction) plus composition, using a pizza ordering app"
---
## **OOP** (EIPA)
Let's use an online pizza application for this example, our app needs to:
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
This *reusable* description is called a class
- defines the structure and behavior objects of that type can have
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

    style Receipt fill:#ffffff,stroke:#e53935,stroke-width:2px,color:#111111
    style Object fill:#ffffff,stroke:#00897b,stroke-width:2px,color:#00695c
    style State fill:#e0f2f1,stroke:#80cbc4,color:#00695c
    style Behavior fill:#ede7f6,stroke:#b39ddb,color:#4527a0
```
The class is the *template*, each object is an individual instance created from it

We can use an *initialization mechanism* to fill out a **new** order's starting information. This is so we can initialize our new object's state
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
	// method 1: instead of letting outside code reach in and overwrite order.paymentStatus = "paid", Order class owns the rule that validates the state
	public void markPaid(boolean confirmed) {
		if (confirmed) {
			this.paymentStatus = "paid";
		}
	}
	public void setQuantity(int i, int qty) {
		if (qty > 0) {
			quantities.set(i, qty);
		}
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
"What *parts or capabilities does it have*" tells us a combo SHOULD NOT inherit from `Pizza` or `Drink`; instead it *contains* the individual items (it can still be a `MenuItem` itself, since it's sold on the menu)
```java
public abstract class MenuItem { // Base class (or interface)
	public String name;
	public double price;
	public abstract double calculatePrice();
	public abstract void display();
}
public class Pizza extends MenuItem { // Single item IS-A MenuItem
	@Override
	public double calculatePrice() { return 12.00; }
	@Override
	public void display() { System.out.println("Large"); }
}
// Combo IS-A MenuItem, and HAS-A pizza, drinks, and side
public class Combo extends MenuItem {
	private Pizza pizza;
	private Drink drink1;
	private Drink drink2;
	private Side side;
	public Combo(Pizza pizza, Drink drink1, Drink drink2, Side side) {
		this.pizza = pizza;
		this.drink1 = drink1;
		this.drink2 = drink2;
		this.side = side;
	}
	@Override
	public double calculatePrice() {
		return (pizza.calculatePrice() + drink1.calculatePrice() + drink2.calculatePrice() + side.calculatePrice()) * 0.90; // sum & apply discount
	}
	@Override
	public void display() { System.out.println("Family Combo"); }
}
```
Building a larger object by combining other objects that have their own responsibilities
	**Insight**: *Inheritance* describes an "IS-A" relationship: a pizza IS-A MenuItem. *Composition* describes a "HAS-A" relationship: a combo "HAS-A" pizza, drinks, and a side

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
The order class SHOULD NOT know how each payment is processed, every new payment provider would cause changes to the order logic
What does every order know? -> Request a payment for a particular amount, find out if payment succeeded
What does it NOT need to know? -> every step the payment provider performs behind the scenes
An **interface** provides us with a way to express this expectation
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
abstract class CardPayment implements PaymentMethod {
	protected final String cardNumber;
	protected final PaymentGateway gateway;
	public CardPayment(String cardNumber, PaymentGateway gateway) {
		this.cardNumber = cardNumber;
		this.gateway = gateway;
	}
}
```

**Abstract** classes (`MenuItem`) are *incomplete* blueprints that cannot be turned into an object on its own, while a **concrete** class (`Pizza`, `Drink`) is a *finished* blueprint that you can use to create actual objects
They provide a **shared foundation** that can contain working methods (`display()`) and shared data (`name`, `price`), requiring subclasses to perform specific operations (`calculatePrice()`)
```java
abstract class MenuItem {
	String name; double price;
	// working method: already complete, inherited as-is by all subclasses
	public void display() { System.out.println(name + "-$" +calculatePrice()); }
	// abstract method: incomplete, MUST be defined by each subclass
	abstract double calculatePrice();
}
class Pizza extends MenuItem {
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
Both help manage complexity, but solve different problems

Connecting abstraction back to our order:
```mermaid
flowchart LR
    subgraph OrderBox["sams_order"]
        direction TB
        details["amount_due = 33.00<br/>payment_status = &quot;unpaid&quot;"]
        paid_mini["payment_status = &quot;paid&quot;"]
    end

    card["card_payment<br/>(APPROVED)"]
    gateway["payment gateway"]

    details --> card
    card --> gateway
    gateway --> card
    card --> paid_mini

```

The order calculates the amount due and *requests* (`process_payment()`) through the selected payment object (`card_payment`)
The payment object handles its own implementation (`PaymentGateway`: authorize -> approved) and returns the result
The order is only marked paid after the order system confirms success

Encapsulation: The order manager its state through controlled operations
Inheritance: Pizza and Drink reuse shared MenuItem behavior
Composition: A family combo brings many MenuItems together
Polymorphism: Each object applies its own pricing rules when calculating its price
Abstraction: The order requests payment through a common operation `process_payment()`


Next: [[SOLID]]
