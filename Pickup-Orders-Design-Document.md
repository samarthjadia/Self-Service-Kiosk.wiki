# `Design Decisions`

## `Backend`
The design for marking an order as picked up mirrors the design for fulfilling an order, as they are closely intertwined in the backend. The **updateOrder(...)** method in the APIOrderController serves as a universal method for updating an order's status, whether it is fulfilled or picked up. To maintain a simplistic yet highly functional design, a boolean field named _'received'_ was added to the Order DAO/Model, indicating whether an order has been picked up. This addition, along with the corresponding setters and getters in the Order DAO/Model, seamlessly integrates with the existing design. No groundbreaking elements were introduced; only an API endpoint and a field were added to support this functionality.


## `Frontend`
Upon logging into the website as a customer and selecting the option to pickup order, a user should be directed into a new window consisting of the users placed orders. If the user has placed no orders then the page will be empty. Each order will show their name, the recipe they ordered, whether the order has been fulfilled or not, and a checkbox to select orders. After selecting an order to pickup, if the order has been fulfilled, the user may click the "Pickup" button to remove it from the list.


***
# `Backend Design Elements`

## `Class Diagram`

### `Original Design`
![](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-4/blob/development/Images/CoffeeMaker_PickupOrders_Backend_StaticDiagram.png?raw=true)

### `Updated Design Elements`
* 1: We made a slight change of naming conventions in this design. The slight change consists of changing the name of the method that handles the "/orders/status/{fulfilled}" endpoint from getUnfulfilledOrders(...) to getFulfillingOrders(...). The functionality of the method itself has remained unchanged.

### `Change log`
* Element 1 changed on April 18, 2024. 

## `Sequence Diagram`

### `Original Design`
![](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-4/blob/development/Images/PickupOrder_SequenceDiagram.png?raw=true)

### `Updated Design Elements`
* No elements have been updated as of iteration 2A. The static design above is version 1.0.

### `Change log`
* No elements have been changed as of iteration 2A. The static design above is version 1.0.

# `Frontend Design Elements`

## `User Roles Flow Map`
![](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-4/blob/main/Images/Pick%20Up%20Order%20Flow%20Map.png)