# Preconditions
* The User has started the Coffee Maker program and has opened "http://localhost:8080/" in a web browser.
* A staff member has added ingredients to the inventory.
* A staff member has created at least one recipe with the ingredients in the inventory.
* The ingredients in the system have enough inventory to make a recipe with.

# Staff Functionality

## Staff Login
<img src="https://media.github.ncsu.edu/user/23849/files/c4f53cc7-3011-49cd-b3bb-fd565e0cb141" width="400" height="300">
  
The user starts on the login page of Coffee Maker.  
  
<img src="https://media.github.ncsu.edu/user/23849/files/1a8ee6ae-9415-4d56-8437-e86dc7b9d161" width="400" height="300">
  
The user is able to sign in as a staff member using the information below and clicking "Sign In"  
> Username: staff  
> Password: pass  
  
<img src="https://media.github.ncsu.edu/user/23849/files/730f6e8f-4df5-45be-8fba-c846e4393572" width="400" height="300">
  
Logging in as a staff member will take you to the Staff home page where the user has the option to  
> Add Ingredients  
> Add Recipes  
> Edit Recipes  
> Delete Recipes  
> Update Inventory  
> Fulfill Orders  
> Check Order History  

***


## Fulfilling an Order (Staff)
<img src="https://media.github.ncsu.edu/user/23849/files/1075cb1e-560b-4be7-8e9f-06b1337aa7d6" width="400" height="300">
  
Given the User has logged in as a Staff member and the Customer has placed an order, the user will click on the "Fulfill Order" tab.  
  
<img src="https://media.github.ncsu.edu/user/23849/files/a069566b-da9d-40a3-88af-f04f5b771c22" width="900" height="300">
  
On the Fulfill Orders page, staff members can see the current inventory of ingredients and a drop-down of orders placed by customers.  
  
<img src="https://media.github.ncsu.edu/user/23849/files/fbf834fd-b3cb-422c-afe7-14ba54478278" width="900" height="400">
  
Selecting an order in the order drop-down will make text appear below with the coffee recipe name and its ingredients. The user will then click the "Submit" button, which will decrease the inventory above and update the order to fulfilled, removing the order from the drop-down. Text will also appear saying "Order has been fulfilled!".  
  
<img src="https://media.github.ncsu.edu/user/23849/files/39fa3a64-0fa5-448f-b5c3-25c783fa4285" width="900" height="300">  

***


## Order History (Staff)
<img src="https://media.github.ncsu.edu/user/23849/files/53fff206-824e-4574-ba2b-7fe93279eaf7" width="500" height="400">
  
Given the User has logged in as a Staff member and the Customer has placed an order, the user will click on the "Order History" tab.  
  
<img src="https://media.github.ncsu.edu/user/23849/files/41c5cf12-e9f9-4153-b931-fbaaf441556d" width="500" height="200">
  
From here the user is able to see all the orders that have been placed, fulfilled, or picked up.  

***


# Customer Functionality

## Customer Login
To login as a Customer, the user will first have to create an account by clicking the "Register" link below.  
<img src="https://media.github.ncsu.edu/user/23849/files/e375629d-c6b4-4be9-9697-edc760221b35" width="400" height="300">
  
<img src="https://media.github.ncsu.edu/user/23849/files/4058644d-bbd1-4bff-90e4-13b5126b94eb" width="400" height="250">
  
On the register page, the user can enter the username and password they want and click the "register" button to create their account. Text will appear saying "Registration successful! Please proceed to the login page." After returning to the login page, the user can sign in as a customer by entering their username and password.  

***


## Placing an Order (Customer)
<img src="https://media.github.ncsu.edu/user/23849/files/dd4d1d19-5157-406b-8cc5-6a424b40cc29" width="400" height="200">
  
Given the User has logged in as a Customer and there is at least one recipe in the system, the user will click on the "Place Order" tab.  
  
On the place order page, the customer is able to enter the name for their order, select a recipe to order, and enter payment for the order. If the customer does not provide enough payment for the recipe, then the order can not be placed.  
<img src="https://media.github.ncsu.edu/user/23849/files/b4c72c0b-ad6f-46e7-91f7-8b253c636d9b" width="900" height="300">
  
After the customer has entered all the fields, they can click the "Submit" button to place the order which the staff will be able to see. Text will appear saying "Order Succesfully placed! Your change is $4".  

***


## Pickup an Order (Customer)
<img src="https://media.github.ncsu.edu/user/23849/files/79e0d863-e513-4267-bb6e-e5048031ed53" width="400" height="200">
  
Given the User has logged in as a Customer, the user will click on the "Pickup Order" tab.  
  
<img src="https://media.github.ncsu.edu/user/23849/files/f375f62e-9048-455e-92ad-3853b96ba888" width="600" height="200">
  
If the customer has not placed any orders then the page will be empty.  
  
If the customer has placed orders then it will be listed on the page as so.  
<img src="https://media.github.ncsu.edu/user/23849/files/26d48150-891a-464f-9332-6248bbf3cae0" width="500" height="200">
  
If the customer's order has been fulfilled by a staff member, then a "Pick Up" button will appear on the right side. Clicking the button will update the order as picked up and remove the order from the list.  
<img src="https://media.github.ncsu.edu/user/23849/files/cbb2e082-91aa-4383-84e4-61803febec6d" width="500" height="200">
  
***
