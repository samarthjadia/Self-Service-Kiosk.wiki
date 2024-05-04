# `Design Decisions`

## `Backend`

Our design for integrating the User Roles functionality does not involve making modifications to any design elements in our current system, allowing for a seamless integration. We have simply added a Controller (UserController), Model (User), Service (UserService), and a Repository (UserRepository). The actual design of these elements mimics the current elements in our system. In our Controller class, we placed our new REST API Endpoints (createUser(...) and verifyUser(...)) which simply supports creating a new customer and verifying a customer's credentials when attempting to login to our system. Our design of the model (User) class is universal for both Customers and Staff members, as it contains a boolean field named "staff" indicating whether the user is a Customer or a Staff Member. Our Service and Repository classes are almost the same as the other Service/Repository classes, with the exception of the class Names.

Overall, our backend design for User Roles is very "plug-in" friendly, in terms of implementation. It does not affect any other current functionality in our system.

## `Frontend`

The first page a user would see is the login page, with fields for credentials, as well as a button that allows users to create customer accounts from another page. The 'Sign Up' page consists of fields for desired credentials, and should validate the password field for basic password security requirements prior to submission. If a given username already exists within the system, this form should print a failure message. Otherwise, it should print a confirmation and/or redirect back to the login page. Upon entering valid credentials on the login page, which shall be verified in the backend, the backend should appropriately serve either a customer or a staff menu, with their respective options.

***
# `Backend Design Elements`

## `Class Diagram`

### `Original Design`

![](https://github.com/samarthjadia/Software-Engineering-Final-Project/blob/main/Images/CoffeeMaker_UserRoles_Backend_StaticDesign.jpg)

### `Updated Design Elements`

* 1 - We removed the verifyUser endpoint from the APIUserController because it was unnecessary due to the authentication support that spring provides with spring security.
* 2 - We added a SecurityConfig class to a new package for authentication, which handles login authentication and the restrictions the two user roles (customer and staff) have, in regards to the pages/endpoints they can access.


### `Change log`

* Change 1 was made in iteration 1B (April 3rd, 2024)
* Change 2 was made in iteration 1B (April 3rd, 2024)

## `Sequence Diagram`

### `Original Design`

This sequence diagram pertains to the User Story (User Story 1 and 2) of a Customer/Staff logging into our system.

![](https://github.com/samarthjadia/Software-Engineering-Final-Project/blob/main/Images/UserRoles_SequenceDiagram.png)

### `Updated Design Elements`

* 1 - The whole authentication process was changed. Originally we did not take spring security into account when considering the design. Spring Security now handles user authentication and intercepts the post requests for the user credentials for authentication.

### `Change log`

* Change 1 was made in iteration 1B (April 3rd, 2024)

# `Frontend Design Elements`

## `User Roles Flow Map`

### `Original Design`

![](https://github.com/samarthjadia/Software-Engineering-Final-Project/blob/main/Images/CoffeeMaker_Login_Wireframe.png)  

### `Updated Design`

![](https://github.com/samarthjadia/Software-Engineering-Final-Project/blob/main/Images/CoffeeMaker_Login_Wireframe_Updated.png)