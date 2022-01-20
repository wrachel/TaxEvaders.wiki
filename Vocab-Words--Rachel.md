### Casting, specifically for Division: 
Casting is converting data from one data type to another data type. Specifically for Division, this usually refers to changing the data type from an int to a double so that the result is accurate if decimal points are needed.
### Casting, specifically for Truncating or Rounding
integers do not store decimal points and truncate all decimal points, so casting is typically used to change an int to a double when decimal points are needed, or from a double to an int when truncating is needed.
> Example for both: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/RachelFRQ6Q2.java#L30
double x = 3.0/5;
The 3.0 makes it so that the result will be 0.6 instead of 0.


### Wrapper Classes
changes primitive data types (like int, double, boolean) into objects. This is typically used to act like objects, so they can be added to HashMaps, etc.
> Example:


###  Concatenation, rules on mixed type Concatenation
 Use the + Operator
> Example: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/rachelfrq4.java#L20     concatenates an int and char by using the "+" operator to create a String

### Math class, specifically Random usage:
 Math class has many methods, it can return the absolute value, do more complex math expressions, but more specifically use the Random method which will generate a random double number greater than or equal to 0.0 and less than 1.0. 
> Example: 

### Compound Boolean Expression
* == equals
* != does not equal
* < less than
* > greater than 
* >= greater than or equal to
* <= less than or equal to
> Example:

### Truth Tables 
![table image](https://github.com/wrachel/TaxEvaders/blob/main/src/main/resources/static/images/truth-table.png)

### De Morgan's Law 
* || is "or" and && is and. For ||, either statement has to be true in order for the boolean to be true, and for && both statements have to be true in order for the boolean to be true. ![De Morgan's Law](https://github.com/wrachel/TaxEvaders/blob/main/src/main/resources/static/images/demorganelaw.png)

### Comparing Numbers, Comparing Strings, Comparing Objects
* equals() method to compare the actual value of a String, or == to compare if the String points to the same java object
* primitive variables (ints) can be compared using ==
* Objects compared using equals() method
> Example:

### for loop & enhanced for loop
* for loop is essentially a simplified while loop while enhanced for loop will iterate through an array
> Example of enhanced for loop: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/rachelfrq6.java#L15
Example of for loop: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/RachelFRQ6Q2.java#L59-L66

### while loop versus do while loop
while loop iterates through a loop while a boolean condition is true, while a do while does a specific action while a boolean condition is true. The while loop tests the condition at the start of each iteration while the do while loop tests the condition after the first iteration has completed.
> Example:

### nested loops
One loop inside another loop. 
> Example: if loop nested in a for loop https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/rachel_frq4_game.java#L38-L58

### Big O notation (Hash map, Binary Search, Single loop, Nested Loop)
????

### Creating a Class, describe Naming Conventions
mixed case where first letter of the internal word is capitalized. Keep class names simple & descriptive.
> Example: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/passwordmanager/controllers/rachel/rachController.java#L16

### Constructor, describe why there is no return
### Accessor methods, relationship to getter
### Mutator methods, relationship to setter, describe void return type
### Static variables, Class variables
### Static methods, Class methods
### this Keyword
### main method, tester methods
### Inheritance, extends
### Subclass constructor, super Keyword
### Overloading a method, same name different parameters
### Overriding a method, same signature of a method
### Abstract Class, Abstract Method
### Object superclass methods: toString(), compare(), clone()
### Late binding of object, referencing superclass object, ie Animal a = new Chicken(); Animal b = new Goat();
### Polymorphism: any of overloading, overriding, late binding