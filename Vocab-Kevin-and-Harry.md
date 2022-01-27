# FRQ Terms

### Casting, specifically for Division // Casting, specifically for Truncating or Rounding
converting data from one data type to another
```java
int a = 3;
int b = 7;

double c = ( (double) a / b);
```
>if `(a / b)` wasn't casted, `c` would equal `0` instead of `0.4285...`. An int will truncate the decimals in order to make it an integer.

### Wrapper Classes, why wrap int, double
using Integer data types as objects
```java
Integer number = 100;
String numberButString = number.toString();
```

### Concatenation, rules on mixed type Concatenation
use the addition operator (+) or String method `concat()`
```java
String phrase = "i just"
String verb = "farted"
int number = 3;
String message = phrase + verb + number + "times.";
message.concat(" Very nice!");
// i just farted 3 times. Very nice!
```
>since the int is being added to the string, the int will be converted into a string

### Math class, specifically Random usage
the Math class allows for more numerical operation such as square root, exponentials, logarithms, and trigonometry
```java
double random = Math.random()
```
>this will print a random number in the interval [0.0, 1)

### Compound Boolean Expression
can be used to check multiple values in an expression

```java
&& // and
|| // or
! // not
if (a && b) {
System.out.println("both a and b are true");
}
```

### Truth Tables
| P | Q | P&&Q | P\|\|Q | !P |
|---|---|------|--------|----|
| T | T | T    | T      | F  |
| T | F | F    | T      | F  |
| F | T | F    | T      | T  |
| F | F | F    | F      | T  |

### De Morgan's Law
```java
!(A && B) = !A || !B
!(A || B) = !A && !B

!(x > 5) = (x <= 5)
!(X < 5) = (x >= 5)
```

### Comparing Numbers // Comparing Strings // Comparing Objects
`equals()` checks the values

`==` checks reference equality (if both point to the same memory location)

### for loop, enhanced for loop
```java
// for loop
for (int i = 0; i < 10; i++) {
// stuff
}

// enhanced for loop
String[] colors = {"red", "green", "blue"};
for (String color : colors) {
// stuff
}
```
>if you need to use the index number, it is better to use a normal for loop

### while loop versus do while loop
while loops loop through a block of code as long as the specified condition is `true`
```java
while (x = 2) {
// stuff
}

int x = 5;
System.out.println("Ready?");
do {
System.out.println("Set...");
i--;
}
while (x > 0);
```
>do/while loop will always be executed at least once since the condition is tested at the end of the loop. a normal while loop tests the function at the beginning.

### nested loops
a loop within a loop
```java
int teams = 3;
int players = 5;

for (int i = 1; i <= teams; i++) {
  System.out.println("Team " + i);
  for (int j = 1; j <= players; j++) {
    System.out.println("   Player " + j);
  }
  System.out.println("-------");
}

/*
Team 1
   Player 1
   Player 2
   Player 3
   Player 4
   Player 5
-------
Team 2
   Player 1
   Player 2
   Player 3
   Player 4
   Player 5
-------
Team 3
   Player 1
   Player 2
   Player 3
   Player 4
   Player 5
-------
*/
```

### Big O notation (Hash map, Binary Search, Single loop, Nested Loop)
the performance of an algorithm - time taken per input size

O(1) - the time it takes for a piece of code to run is constant (doesn't depend on the size of the input, `n`)
- HashMap

O(log n) - running time grows in proportion to the logarithm of the input
- binary search

O(n) - algorithm grows linearly with the size of its input
- for loop

O(n^p) - algorithm runs n^p times
- 1 nested loop is O(n^2); adding another nested loop would make it O(n^3)

### Creating a Class, describe Naming Conventions // Constructor, describe why there is no return // Accessor methods, relationship to getter // Mutator methods, relationship to setter, describe void return type // this Keyword
```java
// naming conventions: don't use single-letter variable names and choose a name that reflects the variable's purpose
public class Chicken {
   private String color;
   private int age;

// no return on the constructor because it isn't called directly by the code
// the "this" keyword refers to the current object and is used to avoid naming conflicts
  public Chicken(String color, int age) {
    this.color = color;
    this.age = age;
  }

// accessor methods access or get the value of the instance variable
  public String getColor() {
    return color;
  }

  public int getAge() {
    return age;
  }

// mutator methods mutate or set the value of the instance variable
// void return type means that nothing is returned
  public void setColor(String color) {
    this.color = color;
  }

  public void setAge(int age) {
    this.age = age;
  }

}
```
### Static variables, Class variables
static or class variables belong to a class and not a particular instance

a common property of all objects

```java
public class Person {
private static String species;
private String name;
...
}
```

### Static methods, Class methods // main method, tester methods
static methods can be called without creating an object of class
```java
public static void main(String[] args) {}
```

### Inheritance, extends // Subclass constructor, super Keyword // Overloading a method, same name different parameters
child class inherits the properties of the parent class

use `super` in order to access the parent class' constructor. it can also be used to access the parent class' variables and methods

overloading a method means that the method is defined multiple times but have different number/order/data-types of parameters
```java
public class Dog {

  private String name;

  public Dog {
  }

  public Dog(String name) {
    this.name = name;
  }

}

public class Poodle extends Dog {

  public Poodle {
    super();
  }

  public Poodle(String name) {
    super(name);
  }

}
```

### Overriding a method, same signature of a method // Late binding of object, referencing superclass object
allows a child class to implement a method that has already been implemented by one of its parent classes
```java
public class Fruit {
  public String sayMessage {
    return "i'm a fruit!";
  }
}

public class Orange extends Fruit {
  @Override
  public String sayMessage {
    return "i'm an orange!";
  }
}
```

### Abstract Class, Abstract Method
you cannot create an instance of or an object for an abstract class

abstract methods can only be used by the class that inherits the abstract class. it has no implementations.
```java
abstract class Student {
  abstract void study();
  void sleep() {
  System.out.println("What is sleep?");  
  }
}

class Bob extends Student {
  void study() {
  System.out.println("I'm studying, mom!");
  }
}
```
### Object superclass methods: toString(), compare(), clone()
toString() returns a value in string format

compare() compares two integers (x,y) and returns
- 0 if x==y
- -1 if x<y
- 1 if x>y

clone() creates an exact copy of an object; creates a new instance of the class and initializes it identically to the given object


### Polymorphism: any of overloading, overriding, late binding
when we have many classes that are related to each other by inheritance

overloading: methods have same name, but different params (early binding)

overriding: subclass provides its own implementation of a method already provided by superclass (late binding)

# PBL Terms

### Web API, REST, FETCH, Async, Request, Response // CRUD
A Web API is an application programming interface for a web server or browser. It allows access to specific features or data of an application through HTTP protocol.

REST, REpresentational State Transfer, an architectural style that provides standards between computer systems on the web for easier communication. REST-compliant systems are called RESTful systems.

REST requires a client to make a request to the server to retrieve or modify data.

HTTP methods:
- GET - retrieve a specific resource
- POST - create a new resource
- PUT - update a specific resource
- DELETE - remove a specific resource

FETCH is a JavaScript interface that makes requests and reponses. The method `fetch()` fetches resources asynchronously.

CRUD stands for Create, Read, Update, and Delete, which are the 4 basic operations for a model. common for constructing web applications.