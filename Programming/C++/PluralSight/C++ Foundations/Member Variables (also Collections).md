When designing a class, we might create **solid objects** where it's always there, there's no polymorphism, it might be a copy:
- a `Person` (Class) might hold a string `firstName` and another string `lastName`
- a `Person` (Class) might have an `EmploymentContract` object within it
What if we wanted to "connect" that class to something else:
- a person *belongs* to a department
- a player *is in* a league
So we may reach for a **reference**. But doing this makes objects hard, or impossible, to copy or assign new values to
Therefore, it's more common to make that member variable a **pointer**:
- more flexible, but ALWAYS remember to check for null
- we should also take a pointers *lifetime* into account

