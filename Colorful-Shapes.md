## Assignment

**Part 1: In this part you are required to specify the version of JDK and IDE that you will use to solve this assignment.**

***

**Part 2: Write the following programs according to the following specifications in your project.**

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

**Part 2.5:** Develop a public class Rectangle to the following specifications: 
1. The class inherits the Shape class. 
2. The class has the following private instance variables: point p2, myColour as string, counterR as an integer which keeps one copy for all instantiated object's of rectangle and counts their numbers. 
3. The class has a multi-argument constructor that creates and sets the values of it's instance variables to the given values. It should invoke it's super-class constructor. Rectangle (Point p1, Point p2, String colourName). 
4. The class has the getter and setter methods for the private instance variables counter. 
5. The class has to override the object's _toString()_ method in order to return a string representation of the Rectangle instance variables as: The Rectangle starts at (0 , 0) and end at (100 , 100) it's colour is green.
6. Implement any methods that are needed. 

**Part 2.6:** Develop a public class MyShapes to the following specifications:
1. The class has one private instance variables HashMapMyShapes, which represents the collection of shapes from class Shape and it's subclasses.
2. The class has a zero-argument constructor that creates it's instance variable myShapes.
3. The class has the method void addOval (Oval oval). It creates the key for the Oval object by concatenating it's type and it's counter , and then it adds the Oval object into the MyShapes collection.
4. The class has the method void addRectangle( Rectangle rectangle). It creates the key of the Rectangle object by concatenating it's type and it's counter, and then it adds the Rectangle object into the MyShapes collection.
5. The class has the method String showShapes(), which returns a string representation for all shapes in the collection or a message "There are no shapes in the collection" if the collection is empty.
6. The class has the method void SaveShapesInFile(), which saves a string representation for all shapes in the collection in a file on your PC or a message "There are no shapes in the collection" if the collection is empty. 
7. Implement any methods that are needed.

**Part 2.7:** Develop a public class TestMain to the following specifications: 
1. The class has a static main method. 
2. The class instantiate the MyShapes class. 
the class has to fill MyShapes instance object by reading the values from the user, the student should design an appropriate menu to allow the user to enter the object's of Ovals and Rectangles. It should check whether the type of 3. The Shape is Oval or Rectangle and then it should use the corresponding methods that are needed to add the object's into myShapes object. 
4. The data of the shapes includes the following, For Oval:the type of the object followed by the point P1 coordinates width, height and colour. For Rectangle:the type of the object followed by the point P1 and P2 coordinates, and it's colour. 
5. It should display on the screen the shapes in MyShapes and the number of Rectangle and Oval object's. 
6. Implement any methods that are needed.

***

**Part 3: Answer all the following questions regarding the above classes specifications:**

**Part 3.1:** What if any the modifications are needed, if the following methods are added to the Colourful Interface? Explain your answer.
```
void makeItCyan(); 
void makeItGreen();
```
**ANSWER:** _In a general way, adding the two above methods in the Colourful interface would imply that every class that implements such an interface would need to be modified by adding the same corresponding methods. Considering the developed project, the impact of any modification like that would not affect the class Shape directly since it is an abstract class.  However, the effect of such modifications would be propagated to each subclass of the Shape class, that is, Oval and Rectangle classes. Those two classes would have to implement the two new methods._


**Part 3.2:** How did you deal with the method _public void assignMyColour(StringcolourName)_ in each of the shapes, Oval and Rectangle classes? Explain your answer.

**ANSWER:** _It was necessary implementing (overriding) that method in each of the shapes classes._

**Part 3.3:** Is it legal to write the following statements in the TestMain class? Explain your answer. 
```
Shape shape1;
Shape shape2 = new Shape();
```
**ANSWER:** _Considering compile errors, the first statement is not illegal. However, it is prone to throw runtime exceptions like a NullPointerException since the shape1 variable is not instantiated, that is, its value is null. On the other hand, the second statement is illegal and produces a compile error. That error is reported because the Shape class is an abstract class and, for this reason, it cannot be instantiated._

**Part 3.4:** What is the relationship between the following classes?
Point class and Shape class 
Oval class and Shape class 

**ANSWER:** _Point and Shape classes are related by means of a relation of composition. A Shape object is composed of a Point object. On the other hand, Oval and Shape classes are related by a relation of inheritance. The Oval class is a subclass of the Shape class._
