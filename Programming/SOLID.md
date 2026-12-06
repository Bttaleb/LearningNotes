---
type: definition
aliases: [SOLID principles]
source: ""
description: "The five SOLID design principles with Java examples, plus how to think in abstractions"
---
## SOLID
Builds on [[OOP]]: these principles are about *using* classes, interfaces, inheritance and composition well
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
		String sql = "INSERT INTO Video (Title, Time, Likes, Views) VALUES ('" + title + "', " + time + ", " + likes + ", " + views + ")";
		stmt.executeUpdate(sql);
	} // this deals with more than the Video class' own fields,
	// so it should move to a separate class that handles database work
}
```
New Version
```java
public class Video {
	private String title;
	private int time;
	private int likes;
	private int views;
	// + getters for each field
	// a video knows how many hours it's been played
	public double getNumberOfHoursPlayed() {
		return (time / 3600.0) * views; 
	}
}
public class UploadVideo { // a video shouldn't know how it's saved to the db
	public void persist(Video video) throws SQLException {
		String url = "someurl//localhost:3666";
		Connection conn = DriverManager.getConnection(url, "root", "");
		Statement stmt = conn.createStatement();
		String sql = "INSERT INTO Video (Title, Time, Likes, Views) VALUES ('" + video.getTitle() + "', " + video.getTime() + ", " + video.getLikes() + ", " + video.getViews() + ")";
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
	private Category category;
	public Category getCategory() { return category; }
	// + getters for likes, views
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
			// adding a SPORTS category means coming back to edit this switch,
			// which is exactly what OCP says to avoid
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

The `switch` violates OCP: every new category forces us to edit `EarningCalculator`. Instead, create one class per category rather than one master class for all categories.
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
"Subtypes must be substitutable for their base types"
- any code that expects a base type must still work properly when handed a subtype instead without breaking behavior or needing special-case checks
- think twice before using inheritance (shouldn't be extended based off the fact that they share something in common)
```java
public class Video {
	//...
	public double getNumberOfHoursPlayed() {
		return (time / 3600.0) * views;
	}
	public void playRandomAd() throws Exception {
		// play an ad
	}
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
The problem: any code that calls `playRandomAd()` on a `Video` expects it to work. A `PremiumVideo` breaks that promise, so it can't safely stand in for a `Video` (the LSP violation). Looping over a mixed list of videos, the new exception could crash the app

Instead we can *refactor* to use **composition** ("favor composition over inheritance"), so `PremiumVideo` no longer pretends to be a `Video`
We define a NEW class `VideoManager`, where all the logic we need is stored within
- classes can now "cherry pick" the behaviors they need
```java
public class VideoManager {
	private String title;
	//...
	private int views;
	
	public double getNumberOfHours() {
		return (time / 3600.0) * views;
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
	public double getNumberOfHoursPlayed() {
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
// 1. The Rulebook (interface)
// Create an interface that just defines the required method, no math
public interface EarningsCalculator {
	double calculateEarnings(Video video);
}
// 2. Specific Tools (Concrete Classes)
// Next, create different classes that follow that rulebook in their own way
public class AdCalculator implements EarningsCalculator {
	public double calculateEarnings(Video video) {
		return video.getViews() * 0.01; // math for ad revenue
	}
}
public class SponsorCalculator implements EarningsCalculator {
	public double calculateEarnings(Video video) {
		return 500.00; // flat rate for sponsored video
	}
}
// 3. The high-level class depends only on the interface
public class Service {
	private final EarningsCalculator calculator;
	public Service(EarningsCalculator calculator) {
		this.calculator = calculator;
	}
	public double calculateEarnings(Video video) {
		return calculator.calculateEarnings(video);
	}
}
// 4. Plug them into Service
Service adService = new Service(new AdCalculator());
adService.calculateEarnings(myVideo); // Runs AdCalculator's math
// Switch to SponsorCalculator without touching Service's code
Service sponsorService = new Service(new SponsorCalculator());
sponsorService.calculateEarnings(myVideo);
```

### Thinking in abstractions
Start by describing *what* your code needs to *do* (verb/capability) rather than *how* it does it or *what* object it uses (concrete noun)
- mental shift from "building a specific machine" to "designing the electrical outlet" that any compatible machine can plug into

1. Design from the caller outward (Consumer-First)
	Instead of creating a class first & figuring out what to call it, write the calling code first as if helper already exists
	- **Concrete thinking**: "I need to create a `StripePaymentProcessor` object and call `chargeCreditCard()`
	- **Abstract Thinking**: "Inside my checkout method, I just need something that can `processPayment(amount)`. I don't care yet whether it's Stripe, PayPal, or a fake test double"
	- **Result**: The method signature you wish you had *becomes* your interface (`PaymentGateway`)
2. Swap Test
	Whenever writing a class or method, ask: "what if tomorrow I had to replace this with a completely different tool, or test it without touching the internet/database?"
	- If code talks directly to MySQL database, swapping to PostgreSQL requires rewriting logic
	- if you put `PayoutRepository` or `VideoStorage` interface in between, swapping implementation becomes a one-line change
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
