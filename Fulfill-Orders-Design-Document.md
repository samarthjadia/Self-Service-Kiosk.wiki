# `Design Decisions`

## `Backend`
This design is very similar to the Place Order User Story design. No new elements were introduced into the design; just additions to pre-existing classes. We already had an APIOrderController so, we added 3 API endpoints to that class that assist in the functionality of fulfilling an order. The endpoints are described in the **'Orders'** section of the API Endpoints wiki. Additionally, we added a few fields to our Order DAO/Model: fulfilled (type: boolean), received (type: boolean). Respectively, the fields represent whether an order has been fulfilled and received. The received isn't necessarily _required_ for this user story, however we decided to add it in as it is just one field in a model class. Lastly, we simply added setters and getters for the newly added fields. This design integrates seamlessly with our current design and allows for the user story to be executed swiftly.


## `Frontend`
Upon logging into the website as a staff and selecting the option to fulfill an order, a user should be directed into a new window consisting of the  current inventory for each ingredient and a dropdown list to select an order. After selecting an order, it will pop out ingredients required for that order. If there is enough inventory to fulfill an order, the user can click " make coffee" to fulfill the order. Otherwise, the user has to "add inventory" first.



***
# `Backend Design Elements`

## `Class Diagram`

### `Original Design`
![](https://github.com/samarthjadia/Software-Engineering-Final-Project/blob/main/Images/CoffeeMaker_FulfillOrders_Backend_StaticDiagram.png?raw=true)

### `Updated Design Elements`
* 1: We made a slight change of naming conventions in this design. The slight change consists of changing the name of the method that handles the "/orders/status/{fulfilled}" endpoint from getUnfulfilledOrders(...) to getFulfillingOrders(...). The functionality of the method itself has remained unchanged.

### `Change log`
* Element 1 changed on April 18, 2024. 

## `Sequence Diagram`

### `Original Design`
![](https://github.com/samarthjadia/Software-Engineering-Final-Project/blob/main/Images/FulfillOrder_SequenceDiagram.png?raw=true)

### `Updated Design Elements`
* No elements have been updated as of iteration 2A. The static design above is version 1.0.

### `Change log`
* No elements have been changed as of iteration 2A. The static design above is version 1.0.

# `Frontend Design Elements`

## `Flow Map`

### `Original Design`

![](https://github.com/samarthjadia/Software-Engineering-Final-Project/blob/main/Images/CoffeeMaker_FulfillOrders_Wireframe.png)
https://wireframe.cc/nRCNam

### `Updated Design`

None

### `Change log`
4/7/24 - Added original design