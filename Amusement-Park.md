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