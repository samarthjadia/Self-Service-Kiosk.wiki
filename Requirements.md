# Introduction
The current CoffeeMaker project is able to add ingredients and recipes, edit recipes, add inventory, delete recipes, and make coffee. CoffeeMaker will now be split into 2 user roles, customer and staff. Customer can order a beverage. Staff can create recipes, ingredients, and maintain inventory. Users must authenticate into the system to access their functionality.

***
# Glossary
**User Roles:**  
Customer: Able to order coffee and track their order.  
Staff: Able to add and delete ingredients/recipes, update inventory, and complete orders.  

***
# Functional Requirements

### User Story 1: Customer Login  
As a customer, I want to be able to login to the system so I place a coffee order.
    
**Acceptance Test:**  
Given the customer has an account in the system and is on the login screen  
When the customer submits login information  
Then the customer can place orders

### User Story 2: Staff Login  
As a staff member, I want to be able to login to the system so I add recipes, maintain inventory, edit recipes. delete recipes, and fulfill coffee orders.  
  
**Acceptance Test:**  
Given the staff member has an account in the system and is on the login screen  
When the user submits login information  
Then the staff member is sent to an admin page where they can maintain the system.

### User Story 3: Customer Sign up  
As a customer, I want to be able to sign up to make an account for Coffeemaker so I can order coffee.  
  
**Acceptance Test:**  
Given the customer does not have an account in the system and is on the login screen  
When the customer clicks sign up and submits login information  
Then the customer can go into Coffeemaker and place orders.

### User Story 4: Customer Orders Coffee
As a customer, I want to place a coffee order so I can drink coffee.  
  
**Acceptance Test:**  
Given the user logs in as a customer and there is a recipe in the system  
When the user orders a coffee  
Then the coffee order will be added to the list of unfulfilled orders  

### User Story 5: Staff fulfills Order
As a staff member, I want to see the list of coffee orders so I can complete the transaction for customers.
  
**Acceptance Test:**  
Given the user logs in as a staff member and an order has been placed and the user is on the screen to fulfill orders  
When the user completes the order  
Then the customer is notified that that order is complete and update the list of orders that need to be 	completed  

### User Story 6: Customer Order Pickup
As a customer, I want to be notified when my coffee is ready so I can pick it up.  
  
**Acceptance Test:**  
Given the user logs in as a customer and orders coffee  
When the order is fulfilled  
Then the user can see that it is completed and can pickup the order  

### User Story 7: Staff Order History
As a staff member, I want to see the order history of customers so I can see which recipes are popular.  
  
**Acceptance Test:**  
Given the user logs in as a staff and there are ingredients and recipes in the system  
When customers place orders  
Then the user can see all the orders that have been placed and picked up by customers    

***
# Non-Functional Requirements
### User Story 1: User Logging in time
As a user, I want to be able to log in quickly so I can access the coffeemaker system with no wait time.
  
**Acceptance Test:**  
Given the user is able to login  
When the user logs in  
Then the user sees the main menu with little wait time  

### User Story 2: Number of Orders a Customer can make
As a customer, I want to be able to add multiple orders at a time so I can buy more coffee.  
  
**Acceptance Test:**  
Given the user logs in as a customer and has ordered coffee  
When the user makes another order  
Then the coffee order will be added to the list of unfulfilled orders  

### User Story 3: Order Queue Capacity
As a Staff member, I want the list of orders to be limited so that work will not get too backed up.
  
**Acceptance Test:**  
Given the list of orders is full at the given capacity  
When the user tries to place an order  
Then the user will be denied  

### User Story 4: Data Privacy
As a Staff member, I want users passwords and coffeemaker data to be private so that those without accounts in the system can see data.
  
**Acceptance Test:**  
Given a user has a customer account and coffeemaker has recipes   
When the user logs in  
Then the user will not be able to see other users orders or the coffeemakers inventory  

### User Story 5: Developers Guide
As a developer, I want a guide about the system so I can add new functionality.  

### User Story 6: Users Guide
As a user, I want a guide about the system so I can understand how to interact with new functionality.  

***
# Constraints
* The backend must be written in Java.  
* The frontend must be written in AngularJS and Html. 
* The system must use MySQL to manage the database for the system.
* The system must use Spring. 
* The system must be implemented using Eclipse IDE.
* The system must use spring Security to authenticate and verify different roles. 


***