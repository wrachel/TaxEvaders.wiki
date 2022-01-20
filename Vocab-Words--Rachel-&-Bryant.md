### Casting, specifically for Division: 
Casting is converting data from one data type to another data type. Specifically for Division, this usually refers to changing the data type from an int to a double so that the result is accurate if decimal points are needed.
> Example: > https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/RachelFRQ6Q2.java#L30
double x = 3.0/5;
The 3.0 makes it so that the result will be 0.6 instead of 0.

### Casting, specifically for Truncating or Rounding
integers do not store decimal points and truncate all decimal points, so casting is typically used to change an int to a double when decimal points are needed, or from a double to an int when truncating is needed.
> https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/RachelFRQ6Q2.java#L30


### Wrapper Classes
changes primitive data types (like int, double, boolean) into objects. This is typically used to act like objects, so they can be added to HashMaps, etc. Use capital letters for wrapper class.
> Example: Integer k = new Integer(53);


###  Concatenation, rules on mixed type Concatenation
 Use the + Operator
> Example: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/rachelfrq4.java#L20     concatenates an int and char by using the "+" operator to create a String

### Math class, specifically Random usage:
 Math class has many methods, it can return the absolute value, do more complex math expressions, but more specifically use the Random method which will generate a random double number greater than or equal to 0.0 and less than 1.0. 
> Example: (int)(Math.random() * 10) prints a random integer between 0 and 10. 

### Compound Boolean Expression
* == equals
* != does not equal
* < less than
* greater than is ">" 
* greater than or equal to is ">="
* <= less than or equal to
> Example: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/rachel_frq4_game.java#L26

### Truth Tables 
![table image](https://github.com/wrachel/TaxEvaders/blob/main/src/main/resources/static/images/truth-table.png)
> Example: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/rachel_frq4_game.java#L26

### De Morgan's Law 
* || is "or" and && is and. For ||, either statement has to be true in order for the boolean to be true, and for && both statements have to be true in order for the boolean to be true. ![De Morgan's Law](https://github.com/wrachel/TaxEvaders/blob/main/src/main/resources/static/images/demorganelaw.png)
> Example: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/rachel_frq4_game.java#L26

### Comparing Numbers, Comparing Strings, Comparing Objects
* equals() method to compare the actual value of a String, or == to compare if the String points to the same java object
* primitive variables (ints) can be compared using ==
* Objects compared using equals() method
> Example: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/rachelfrq3.java#L44-L51

### for loop & enhanced for loop
* for loop is essentially a simplified while loop while enhanced for loop will iterate through an array
> Example of enhanced for loop: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/rachelfrq6.java#L15
Example of for loop: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/RachelFRQ6Q2.java#L59-L66

### while loop versus do while loop
while loop iterates through a loop while a boolean condition is true, while a do while does a specific action while a boolean condition is true. The while loop tests the condition at the start of each iteration while the do while loop tests the condition after the first iteration has completed.
> Example of while loop: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/bryant/CoinGame.java#L46-L66 

### nested loops
One loop inside another loop. 
> Example: if loop nested in a for loop https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/rachel_frq4_game.java#L38-L58

### Big O notation (Hash map, Binary Search, Single loop, Nested Loop)
The mathematical notation that describes the limit behavior of a function as it tends towards a value or infinity. Essentially, it helps explain the overall efficiency or scalability of a certain algorithm by explaining how long it takes an algorithm to run.
* Example: O(1) time is constant time, runs relative to input. Input array could be 1 item or 100000 items but the method requires one step.
* Example: O(n) is linear time, n is the number of items in the array; has to do an action n times
* Example: O(n^2) method runs in quadratic time, so if n=10, then action has to occur 100 times or 10^2. 
* n is typically input or size of input

### Creating a Class, describe Naming Conventions
mixed case where first letter of the internal word is capitalized. Keep class names simple & descriptive.
> Example: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/passwordmanager/controllers/rachel/rachController.java#L16

### Constructor, describe why there is no return
Constructors are a non-static method with a void return type. It is the method that is called when an object is instantiated. 
> Example: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/rachel_frq4_game.java#L9-L13 or 
https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/rachel_Invitation.java#L7-L10


### Accessor methods, relationship to getter
Another term for "getters" -> essentially retrieve information about an object. 
> Example: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/rachelfrq5q2.java#L29-L31

### Mutator methods, relationship to setter, describe void return type
Essentially a setter -> essentially "set" information about an object. They have a void return type, or essentially they do not need a return statement. 
> Example: public void setName(String name){
     this.name = name;
}

### Static variables, Class variables
Static variables (class variables) are declared with the "static keyword." They belong to a class  
> Example: public static int i;
> Example: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/bryant/passwordGenerator.java#L5

### Static methods, Class methods
Methods that can be called without creating on object of class. For example, the main() method. They can only call other static methods. 
> Example: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/passwordmanager/Main.java#L11

### this Keyword
when the same name used for the instance variable is used for a parameter, the "this" keyword can be used to delineate between the two. This refers to the current object in a method or constructor. 
> Example: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/rachelfrq5q2.java#L9-L16

### main method, tester methods
tester methods: Used in console, essentially console print statements that are used to check whether certain code is working. The main method is minimal work and runs the project.
> Example: main method- https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/passwordmanager/Main.java & tester method - https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/LightSequence.java#L22

### Inheritance, extends
When one class (subclass/child class) inherits the functionality of the parent class
> Example: https://github.com/wrachel/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/DataOps/genericDataModel/Animal.java#L7 

### Subclass constructor, super Keyword
The superclass constructor is called from the first line of a subclass constructor using the keyword super(). The super keyword calls parent class' constructors. 
> Example: https://github.com/wrachel/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/DataOps/genericDataModel/Animal.java#L21-L23

### Overloading a method, same name different parameters
allows a class to have more than one method having the same name, but with different arguments/parameters. 
> Example: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/frqs/rachel/rachelfrq5q2.java#L9-L16

### Overriding a method, same signature of a method
When the overriding method has the same name, number & type of parameters and same return type as the method it overrides. Seen in polymorphism.
> Example: https://github.com/wrachel/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/DataOps/genericDataModel/Animal.java#L36-L50

### Abstract Class, Abstract Method
A class or method that is declared abstract. Abstract classes can not be instantiated but can have subclasses where the abstract class must be inherited. Abstract methods can only be used in an abstract class. They have no body, which is provided by the subclass.
> Example: https://github.com/wrachel/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/DataOps/genericDataModel/Generics.java#L12 and 

### Object superclass methods: toString(), compare(), clone()
toString() returns value in a string format 
Overriding toString() method - able to return value of object
> Example: https://github.com/wrachel/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/DataOps/genericDataModel/Generics.java#L23

### Late binding of object, referencing superclass object, ie Animal a = new Chicken(); Animal b = new Goat();
When an object is assigned to a variable declared to be of type Object. Essentially cases of run time polymorphism are late binding (happen at compile time, can't be overridden)
> Example: https://github.com/wrachel/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/DataOps/genericDataModel/Alphabet.java#L61


### Polymorphism: any of overloading, overriding, late binding
Object can take many forms; can pass more than one is-a test 
* compile-time polymorphism: call method resolved at compile-time
* run time polymorphism : call method resolved at run time
> Example: ![example](https://github.com/wrachel/TaxEvaders/blob/main/src/main/resources/static/images/overloading.PNG)

### Web API, REST, FETCH, Async, Request, Response
> Example: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/passwordmanager/controllers/controller.java#L302-L315

### CRUD
> Example: https://github.com/wrachel/TaxEvaders/blob/main/src/main/java/com/project/passwordmanager/sql_helper.java#L29
