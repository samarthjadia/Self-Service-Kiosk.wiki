# `Design Decisions`

## `Backend`

The design for fulfilling orders closely resembles the Place Order User Story design, utilizing existing classes without introducing new elements. The APIOrderController, which was already present, was extended with three API endpoints to facilitate order fulfillment functionality. These endpoints are detailed in the **'Orders'** section of the API Endpoints wiki. Furthermore, the Order DAO/Model was enhanced with two boolean fields: fulfilled and received, indicating whether an order has been fulfilled and received, respectively. Although the received field is not strictly necessary for this user story, it was included as a single field in the model class. Finally, setters and getters were added for the newly introduced fields. This design seamlessly integrates with the existing architecture, enabling swift execution of the user story.

## `Frontend`

Upon logging into the website as a customer and selecting the option to place an order, a user should be taken to an order form. This form will consist of three required fields for the pickup name, order quantity, and payment provided, as well as a dropdown for an item to the order. These fields should be validated and the 'Place Order' button should be dis/activated accordingly. Additionally, the order total should be displayed alongside the field for payment given.

***
# `Backend Design Elements`

## `Class Diagram`

### `Original Design`

![](https://github.com/samarthjadia/Software-Engineering-Final-Project/blob/main/Images/CoffeeMaker_PlaceOrder_StaticDiagram.png)

### `Updated Design Elements`

* 1: We added an api endpoint ("/users/username") to our APIUserRoles class handled by the method getUsername(...). This endpoint is used for getting the username when assign a username to its respective order, when in the process of placing an order.

### `Change log`

* Element 1 was changed on April 18th, 2024.

## `Sequence Diagram`

### `Original Design`

This User Story pertains to the User Story of a Customer Ordering a Coffee (User Story 4).

![](https://github.com/samarthjadia/Software-Engineering-Final-Project/blob/main/Images/PlaceOrder_SequenceDiagram.png)

### `Updated Design Elements`

* No elements have been updated. The sequence diagram above is version 1.0.

### `Change log`

* No changes have been made. The sequence diagram above is version 1.0.

# `Frontend Design Elements`

## `Place Order Flow Map`
![](https://github.com/samarthjadia/Software-Engineering-Final-Project/blob/main/Images/Place%20Order%20Flow%20Map.png)