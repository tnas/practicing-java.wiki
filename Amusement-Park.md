## Assignment

Your job is to implement a simple amusement park information system that keeps track of admission tickets and merchandise in the gift shop. The information system consists of three classes including a class to model tickets, a class to model gift shop merchandise, the amusement park, and the amusement park tester. The gift shop supports access to specific merchandise in the park’s gift shop and to purchase the merchandise or to order new merchandise for the gift shop. The UML diagram for each class (except the tester class) is given below.

1. Develop a simple class that models admission tickets. Each admission is described by several instance fields:
    1. A ticket number as a long integer to identify the unique ticket,
    2. A ticket category represented as a String to store the category of the ticket (i.e. adult, child, senior),
    3. A ticket holder represented as a String to store the name of the person who purchased the ticket,
    4. A date represented as a Date to store the admission date for the ticket,
    5. A price represented as a double to store the price of the ticket,
    6. A purchase status represented as a boolean to indicate if the ticket has been purchased (or is reserved).

<table>
<tr><td align="center">Ticket</td></tr>
<tr><td>
-number : long<br>
-category : String<br>
-holder : String<br>
-date : Date<br>
-price : double<br>
+Ticket (String, String, Date, double, boolean)<br>
+setPrice(double)<br>
+changePurchaseStatus(boolean)<br>
+getNumber() : long<br>
+getCategory() : String<br>
+getHolder() : String<br>
+getDate() : String<br>
+getPrice() : double<br>
+toString() : String<br>
</td></tr>
</table>

In addition to these fields, the class has the following constructors and methods:
* A parameterized constructor that initializes the attributes of a ticket.
* _setPrice(double price)_ to change the price of a textbook.
* _changePurchaseStatus(boolean newStatus)_ to change the purchase status of the ticket.
* Accessor methods for all instance fields.
* _toString()_ to return a neatly formatted string that contains all the information stored in the instance fields.

2. Develop a simple class that models merchandise available in the gift shop such as t-shirts, sweatshirts, and stuffed animals. The class has several instance fields:
    1. An ID as a long integer to identify the specific merchandise item,
    2. A category as a String to store the specific type of merchandise,
    3. A description as a String to store the description of the merchandise,
    4. A price represented as a double to store the price of the merchandise,
    5. An instock as a boolean to indicate if the merchandise is instock or on-order.
    6. A parameterized constructor that initializes the attributes of a merchandise item.
    7. _setPrice(double price)_ to change the price of the merchandise.
    8. _setInstock(boolean newStatus)_ to change the status of the merchandise item.
    9. Accessor methods for all instance fields.
    10. _toString()_ to return a neatly formatted string that contains all the information stored in the instance fields.

Valid values for category include "T-Shirt", "Sweatshirt", and "Stuffed Animal", as well as any additional category you choose to support. If invalid values are entered, an error message must be printed and the category instance field must be set to "UNKNOWN". 

<table>
<tr><td align="center">Merchandise</td></tr>
<tr><td>
-id : long<br>
-category : String<br>
-description : String<br>
-price : double<br>
-inStock : boolean<br>
</tr></td>
<tr><td>
+Merchandise(String, String, String, double, boolean)<br>
+setPrice(double) +setInstock(boolean)<br>
+getId() : String<br>
+getCategory() : String<br>
+getDescription() : String<br>
+getPrice() : double<br>
+getInstock() : boolean<br>
+toString() : String<br>
</td></tr>
</table>

3. Develop class AmusementPark that keeps track of tickets and gift shop inventory. The AmusementPark uses two ArrayLists to store Ticket and Merchandise objects. The AmusementPark provides several methods to add merchandise to the gift shop and to access merchandise. The following UML diagram describes the class, the constructor, and the methods:
    1. The class has three instance fields:
        1. name, the name of the bookstore
        2. tickets, an ArrayList&lt;Ticket&gt; storing Ticket objects
        3. merchandise, an ArrayList&lt;Merchandise&gt; storing Merchandise objects
        4. _getName()_ returns the name of the bookstore.
        5. _getTicketDates()_ returns an ArrayList&lt;Date&gt; of all the dates for which tickets are still available. If there are no tickets available, an empty list is returned.
        6. _getTickets (Date date)_ returns an integer indicating the number of tickets available for the specified date.
        7. _getTicket(long id)_ returns the Ticket that matches the specified id. If there is no Ticket matching the given id, null is returned.
        8. _getMerchandise()_ returns an ArrayList&lt;Merchandise&gt; of all the inventory (in-stock and ordered). This method must create a separate copy of the ArrayList before it returns the list. If there are no merchandise items in the AmusementPark, an empty list is returned.
        9. _getMerchandise(String category)_ returns a list of Merchandise objects whose category matches the specified category. For example, if called with "T-shirt" the method returns all Merchandise objects with the category "T-shirt" as a new list. This method must create a new copy of an ArrayList that stores all the matched Merchandise objects. If no items in the AmusementPark match the given name, an empty list is returned.
        10. _getMerchandise(long id)_ returns the merchandise item that matches the specified id. If there is no merchandise item matching the given id, null is returned.
        11. _addTicket(Ticket)_ adds a new Ticket to the inventory of the AmusementPark.
        12. _addMerchandise(Merchandise)_ adds a new Merchandise to the inventory of the AmusementPark.
        13. _buyMerchandise(String id)_ removes a Merchandise object from the list of merchandise of the AmusementPark. If the id does not match any Merchandise object in the list, an exception is thrown.
        14. _buyTicket(String id)_ removes a Ticket object from the list of ticket items of the AmusementPark. If the id does not match any Ticket object in the list, an exception is thrown.

<table>
<tr><td align="center">AmusementPark</td></tr>
<tr><td>
-tickets : ArrayList&lt;Ticket&gt;<br>
-merchandise : ArrayList&lt;Merchandise&gt;<br>
-name : String
</tr></td>
<tr><td>
+AmusementPark(String)<br>
+getName() : String +getTicketDates() : ArrayList&lt;Date&gt;<br>
+getTickets(Date date) : int<br>
+getTicket(long id) : Ticket<br>
+getMerchandise() : ArrayList&lt;Merchandise&gt;<br>
+getMerchandise(String category) : ArrayList&lt;Merchandise&gt;<br>
+getMerchandise(long id) : Merchandise<br>
+addTicket(Ticket)<br>
+addMerchandise(Merchandise)<br>
+buyMerchandise(String id)<br>
+buyTicket(String id)
</td></tr>
</table>

4. Design a tester class called AmusementParkTester. The tester class has a main() method and tests the functionality of the class AmusementPark as follows:
    1. Create AmusementPark and name it "Walden Amusement Park".
    2. Create a minimum of three Ticket objects and add them to the bookstore.
    3. Create Apparel objects, at least two of each category, and add them to the AmusementPark.
    4. Set up a loop to:
        1. Display a short menu that allows a user to perform different actions in the gift shop such as looking up tickets or merchandise or purchasing items. Use all of the accessor methods in the AmusementPark to access specific items. Use the given methods to make purchases.
        2. Prompt the user for a specific action.
        3. Depending on the specific action prompt the user for additional input such as the id of a ticket or merchandise category, etc. You might want to use static methods in _main()_ to handle each menu item separately.
        4. Perform the action and display results such as the list of merchandise that the user has requested. Use the _toString()_ method to display AmusementPark items on the screen.
        5. Prompt the user for continued access to the AmusementPark or to end the program.

Your program should handle input errors gracefully. For example, if a particular ticket is searched and not found, the program should display a message such as "Selected ticket not found.".

**Implementation Notes:**
1. All accessor methods in AmusementPark must create a new ArrayList to copy objects into the new list. This requires loops to access objects from the corresponding instance fields and adding them to the new ArrayList.
2. Proper error handling is essential for this project.
3. Javadoc must be used to document AmusementPark, Ticket, and Merchandise.

**Submission Requirements:** Your project submission should have four files for this assignment.
1. Ticket.java - The Ticket class,
2. Merchandise.java - The Merchandise class,
3. AmusementPark.java - The AmusementPark class,
4. AmusementParkTester.java - A driver program for testing your AmusementPark class.