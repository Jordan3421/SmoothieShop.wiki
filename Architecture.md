## Project flowchart:
![](https://imgur.com/PkjwX94.png)

## Project Class Diagram: 
![](https://imgur.com/rqvolk4.png)

UML:
![](https://imgur.com/aRqk5Kk.png)

The architecture as shown in the above diagrams, is to read data from the csv files we have which contain the menu for the Smoothie Shop and also the custom ingredients. We have a ReadCSVFile class which is using an adapter interface to allow the functionality to be swapped out for testing purposes and within this class it goes through the csv file and adds the information to a list. We are then using the functions within ReadCSVFile class inside another class ReadSmoothieFile which is specifically made for reading the smoothie menu and returns the list. 

The ReadSmoothieFile class is then used within the main class of the program, CustomerOrder. Within this class, we have various functions to deal with the customers order. addItem function is used to go through the data contained within ReadSmoothieFile and then uses InputConsole class to present the option to the user for picking the smoothies they want based on the number on the menu. The option selected by the user is then added to another list which contains their order. If the customer selects custom smoothie, the custom smoothie class is called so they can create their own smoothie. 

The list from addItems is then passed to the orderReview function which displays the current order to the customer. After that, the customer is asked to confirm they are happy with this order and if they would want to remove items or pay. If they select remove items, they are taken to the remove items function which allows them to remove items from their current order by popping it from the list. If they select pay order then they are taken to the orderTotal which tells them the total cost for the order.

Within the engine file, the CustomerOrder functions would be called one by one, with the CustomerFunds class being used to get the starting balance at start of order and the remaining balance at end of order. 