## Assignment

**Part 2.1:** Develop an interface Colourful to the following specifications: It includes one public method _assignMyColour(String color)_. When this method is implemented, it should set the color of its object by the given value as its argument.

**Part 2.2:** Develop a public class point to the following specifications:
1. The class has two private instance variables: until x and y. 
2. The class has a multi-argument constructor that sets the values of it's instance variables to the given values.
3. The class has a zero-argument constructor that sets the values of it's instance variables to their default values.It should invoke the multi-argument constructor. 
4. The class has the getter and setter methods for the instance variables.

**Part 2.3:** Develop a public abstract class Shape to the following specifications:
1. The class implements the colourful interface.
2. The class has one private instance variable: point p1.
3. The class has a one-argument constructor that creates and sets the value of it's instance variable to the given value of p1.
4. The class has to override the object's _toString()_ method in order to return a string with representation of the point instance variables as: (x, y). 
5. Implement any methods that are needed. 

**Part 2.4:** Develop a public class Oval to the following specifications:
1. The class inherits the Shape class. 
2. The class has the following private instance variables: width and height as an integer, myColour as string, counterO as an integer which keeps one copy for all instantiated object's of oval and count their numbers.
3. The class has a multi-argument constructor that creates and sets the values of it's instance variables to the given values. It should invoke it's super-class constructor. 
4. The class has the getter and setter methods for the private instance variables width, height, counterO. 
5. The class has to override the object's _toString()_ method in order to return a string representation of the Oval instance variables as: the Oval in (10 ,10) it's width is 80 it's height is 90 it's colour is red. 
6. Implement any methods that are needed. 

