# How to Navigate Kevin's FRQS
1. Visit the runtime link: [Nighthawk Security Application](https://taxevasion.pentahex.xyz/)
2. In the navigation bar, click `MINILABS` and then `KEVIN`.
3. On the right side of the screen is a list of the different FRQS. Press any to view the FRQ for the respective unit.
4. In the individual FRQ pages, under the title there is a link to the code.

# FRQ Highlights
## FRQ 2

### Calling a Constructor
```java
LightSequence gradShow = new LightSequence("0101 0101 0101");
```
### Calling a Method
```java
gradShow.display();
```
### Using a Setter Method
```java
gradShow.changeSequence("0011 0011 0011");
```
### Substrings and Concatenation
```java
public String insertSegment(String segment, int ind) {
        return seq.substring(0, ind) + segment + seq.substring(ind);
}
```
```java
int index = oldSeq.indexOf(segment);
String newSeq = oldSeq.substring(0, index) + oldSeq.substring(index + segment.length());
```
### Math.sqrt()
```java
System.out.println(Math.sqrt(a*a + b*b));
```

## FRQ 3

### Using if/else Statements
```java

if(rsvp) {
    System.out.println("attending");
} else {
    System.out.println("not attending");
}

// OR
System.out.println(rsvp ? "attending" : "not attending");
```
### Switch Statement
```java
public String foodSelection(int selection) {
    String food = "";
    switch(selection) {
        case 1:
            food = "beef";
            break;
        case 2:
            food = "chicken";
            break;
        case 3:
            food = "pasta";
            break;
    }
    return food;
}
```

## FRQ 4

### for loops
```java
for(int i=0; i<10; i++) {
    // do stuff
}
```
### while loops
```java
int i = 0;
while(i<10) {
    //do stuff
    i++;
}
```
### nested loops
basically a loop within a loop

## FRQ 5

### Class Anatomy
```java
public class Chicken {
   private String color;
   private int age;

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
  public void setColor(String color) {
    this.color = color;
  }

  public void setAge(int age) {
    this.age = age;
  }

}


```

## FRQ 6

### Arrays
```java
String[] words = {"ten", "fading", "post", "card", "thunder", "hinge", "trailing", "batting"};
System.out.println(words[0]);
```
### Enhanced For Loop
does not use index numbers
```java
for (String word : words) {
    // do stuff
}
```

## FRQ 7

### ArrayLists
```java
ArrayList<String>() names = new ArrayList<>();
ArrayList<String>() dogs = new ArrayList<>();

dogs.clear(); // clears ArrayList dogs
dogs.addAll(names); // adds all the values of ArrayList names to ArrayList dogs
names.add("Kevin"); // adds "Kevin" to ArrayList names
names.add(2, "Bob"); // adds "Bob" to ArrayList names after the 2nd element, so it will be the 3rd element
names.remove(2); // removes the element at index 2 of ArrayList names
```

## FRQ 8

### 2D Arrays
To traverse a 2D Array, you should use a nested loop.
```java
int highestYield = 0;
int highestI = 0;
int highestJ = 0;
for(int i = 0; i<farmPlots.length; i++) {
    for(int j = 0; j<farmPlots[i].length;j++) {
        if(Objects.equals(farmPlots[i][j].getCropType(), c)) {
            if(farmPlots[i][j].getCropYield()>highestYield) {
                highestYield = farmPlots[i][j].getCropYield();
                highestI = i;
                highestJ = j;
            }
        }
    }
}
```

## FRQ 9

### Superclasses and Subclasses
```java
public class Herbivore extends Animal
```

### super keyword and overriding
```java
@Override
public String toString() {
    return super.toString() + " with tusks " + tuskLength + " meters long";
}
```

## FRQ 10

### Recursion
a loop that basically calls itself
```java
public static int gcf(int a, int b) {
    if(a%b == 0) {
        return b;
    }
    return gcf(b, a%b);
}
```