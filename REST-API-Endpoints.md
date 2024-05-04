# Current Endpoints

## Recipes
### `createRecipe(Recipe recipe)`
`POST /recipes` creates a new recipe in the system.
### Data Details
If there are fewer than 3 recipes stored in the system and `POST /recipes` is called with a valid uniquely named recipe in its JSON RequestBody, the recipe will be saved to the system and a `200/OK` wil be returned. If an ingredient unfamiliar to the system is in the recipe, it will be registered. Otherwise, an error response is returned (see [Return Codes](#return-codes) for details). An example valid RequestBody:
```json
{
  "name": "Mocha",
  "price": 10,
  "ingredients": {
    "sugar": 2,
    "milk": 3,
    "coffee": 5,
    "chocolate": 3
  }
}
```
### Return Codes
| HTTP Code | Status | Description |
|---|---|---|
| <div align='center'>200</div> | <div align='center'>OK</div> | Endpoint executed successfully. |
| <div align='center'>400</div> | <div align='center'>Bad Request</div> | Invalid RequestBody JSON. May indicate there are no ingredients or invalid field values. |
| <div align='center'>409</div> | <div align='center'>Conflict</div> | Endpoint already contains a recipe with the given name. |
| <div align='center'>507</div> | <div align='center'>Insufficient Storage</div> | Endpoint has 3 or more recipes stored in it. |
***
### `editRecipe(Recipe recipe)`
`PUT /recipes/{name}` updates a recipe in the system.
### Description
This API endpoint updates a recipe in CoffeeMaker with the new values provided. Unlike the inventory, the new values will overwrite the previous values instead of being added to the ones already stored. If an ingredient previously in the recipe is not included in the request to `PUT /recipes/{name}` then the ingredient is removed from the recipe. On the other hand, if a new ingredient is added to the PUT request, then the ingredient is added to the recipe. The recipe will be updated in the system and a `200/OK` will be returned. Any invalid fields will result in `400/BAD_REQUEST`. If the recipe can not be found with the given name, a `404/NOT_FOUND` will be returned.

### Data Details
If CoffeeMaker already contains the following recipe:
```json
{
  "name": "Mocha",
  "price": 10,
  "ingredients": {
    "sugar": 3,
    "milk": 3,
    "coffee": 5,
    "chocolate": 4
  }
}
```
We make a request, `PUT /recipes/Mocha` and pass in the following:
```json
{
  "name": "Mocha",
  "price": 8,
  "ingredients": {
    "sugar": 2,
    "coffee": 4,
    "chocolate": 3,
    "whipped cream": 1
  }
}
```
### Return Codes
| HTTP Code | Status | Description |
|---|---|---|
| <div align='center'>200</div> | <div align='center'>OK</div> | Endpoint executed successfully. |
| <div align='center'>400</div> | <div align='center'>Bad Request</div> | Invalid RequestBody JSON. May indicate there are no ingredients or invalid field values. |
| <div align='center'>404</div> | <div align='center'>Not Found</div> | Endpoint is called with a nonexistent recipe name. |
***
## Ingredients
### `getIngredients()`
`GET /ingredients` returns a list of all ingredient names currently registered in the system.
### Data Details
If there are ingredients registered in the system, this will return an array of unique strings formatted in JSON, as follows:
```json
[
  "sugar",
  "milk",
  "coffee",
  "chocolate"
]
```
If there are no ingredients registered in the system, an empty JSON list will be returned:
```json
[ ]
```
### Return Codes
| HTTP Code | Status | Description |
|---|---|---|
| <div align='center'>200</div> | <div align='center'>OK</div> | Endpoint executed successfully. |
***
### `getIngredient(String name)`
`GET /ingredients/{name}` returns the amount of an ingredient stored in the system.
### Data Details
If there is an ingredient in the system with the name 'chocolate', calling `GET /ingredients/chocolate` would return a `200/OK` and an integer quantity of chocolate stored in the system. If the ingredient is not registered in the system, a `404/Not Found` is returned.
### Return Codes
| HTTP Code | Status | Description |
|---|---|---|
| <div align='center'>200</div> | <div align='center'>OK</div> | Endpoint executed successfully. |
| <div align='center'>404</div> | <div align='center'>Not Found</div> | Endpoint is called with a nonexistent ingredient name. |
***
### `addIngredient(Ingredient ingredient)`
`POST /ingredients` registers a new ingredient in the system with an initial amount in the inventory.
### Data Details
If there is no other ingredient with the same name and the initilizing quantity indicated is a positive integer, the ingredient will be registered in the system and have the corresponding quantity stored in the inventory set. Otherwise, an error response is returned (see [Return Codes](#return-codes-3) for details). An example valid RequestBody:
```json
{
  "name": "chocolate",
  "quantity": 8
}
```
### Return Codes
| HTTP Code | Status | Description |
|---|---|---|
| <div align='center'>200</div> | <div align='center'>OK</div> | Endpoint executed successfully. |
| <div align='center'>400</div> | <div align='center'>Bad Request</div> | Invalid RequestBody JSON. May indicate an invalid quantity. |
| <div align='center'>409</div> | <div align='center'>Conflict</div> | Endpoint already contains an ingredient with the given name. |


# New Endpoints

## User
### `verifyUser( @RequestBody final User user )`
`POST /users` verifies that the given user is in the system and that the username/password is correct.
### Data Details
If the user is registered in the system it will return a `200/OK`. The user will input the username and password as such:
```json
{
  "username": "user1",
  "password": "password",
  "staff": "false"
}
```
### Return Codes
| HTTP Code | Status | Description |
|---|---|---|
| <div align='center'>200</div> | <div align='center'>OK</div> | Endpoint executed successfully. |
| <div align='center'>404</div> | <div align='center'>Not Found</div> | Endpoint is called with a nonexistent user name. |
***
### `createUser( @RequestBody final User user )`
`POST /users` creates a new user in the system.
### Data Details
`POST /users` is called with a valid uniquely named user in its JSON RequestBody, the user will be saved to the system and a `200/OK` will be returned.
```json
{
  "username": "user1",
  "password": "password",
  "staff": "false"
}
```
### Return Codes
| HTTP Code | Status | Description |
|---|---|---|
| <div align='center'>200</div> | <div align='center'>OK</div> | Endpoint executed successfully. |
| <div align='center'>400</div> | <div align='center'>Bad Request</div> | Invalid RequestBody JSON. This may indicate there are invalid field values. |
***
## Orders
### `createOrder( @RequestBody final Order order )`
`POST /orders` creates a new order in the system.
### Data Details
`POST /orders` is called with a valid order in its JSON RequestBody, the order will be saved to the system and a `200/OK` will be returned.
```json
{
  "username": "username1",
  "name": "name",
  "payment": 10,
  "recipe": "Mocha"
  "fulfilled": 0,
  "picked up": 0
}
```
### Return Codes
| HTTP Code | Status | Description |
|---|---|---|
| <div align='center'>200</div> | <div align='center'>OK</div> | Endpoint executed successfully. |
| <div align='center'>400</div> | <div align='center'>Bad Request</div> | Invalid RequestBody JSON. This may indicate there are invalid field values. |
***
### `getOrders()`
`GET /orders` gets all orders in the system.
### Data Details
If there are orders registered in the system, this will return an array of Order objects formatted in JSON, as follows:
```json
[
  {
    "id": 1
    "username": "username1",
    "name": "name",
    "payment": 10,
    "recipe": "Mocha"
    "fulfilled": 0,
    "picked up": 0
  },
  ...
]
```
If there are no orders in the system, an empty JSON list will be returned:
```json
[ ]
```
### Return Codes
| HTTP Code | Status | Description |
|---|---|---|
| <div align='center'>200</div> | <div align='center'>OK</div> | Endpoint executed successfully. |
***
### `getFulfillingOrders(Boolean fulfilled)`
`GET /orders/status/{fulfilled}` gets all orders that are either fulfilled or unfulfilled in the system.
### Data Details
If there are orders registered in the system, this will return an array of Order objects formatted in JSON, as follows:
```json
[
  {  
    "id": 1
    "username": "username1",
    "name": "name",
    "payment": 10,
    "recipe": "Mocha"
    "fulfilled": 0,
    "picked up": 0
  },
  ...
]
```
If there are no orders in the system, an empty JSON list will be returned:
```json
[ ]
```
### Return Codes
| HTTP Code | Status | Description |
|---|---|---|
| <div align='center'>200</div> | <div align='center'>OK</div> | Endpoint executed successfully. |
***
### `getCustomerOrders(String name)`
`GET /orders/{name}` gets all orders that were placed by a specific customer.
### Data Details
If there are orders registered in the system, this will return an array of Order objects formatted in JSON, as follows:
```json
[
  {  
    "id": 1
    "username": "username1",
    "name": "name",
    "payment": 10,
    "recipe": "Mocha"
    "fulfilled": 0,
    "picked up": 0
  },
  ...
]
```
If there are no orders in the system, an empty JSON list will be returned:
```json
[ ]
```
### Return Codes
| HTTP Code | Status | Description |
|---|---|---|
| <div align='center'>200</div> | <div align='center'>OK</div> | Endpoint executed successfully. |
***
### `updateOrder( @RequestBody final Order order )`
`PUT /orders` updates either the fulfilled or picked up boolean.
### Data Details
`PUT /orders` is called with a valid order in its JSON RequestBody, the order will be updated and a `200/OK` will be returned.
```json
{  
  "id": 1
  "username": "username1",
  "name": "name",
  "payment": 10,
  "recipe": "Mocha"
  "fulfilled": 1,
  "picked up": 1
}
```
### Return Codes
| HTTP Code | Status | Description |
|---|---|---|
| <div align='center'>200</div> | <div align='center'>OK</div> | Endpoint executed successfully. |
| <div align='center'>400</div> | <div align='center'>Bad Request</div> | Invalid RequestBody JSON. This may indicate there are invalid field values. |
***
### `getUsername( final Authentication authentication )`
`GET /users/username` returns the username of the user logged into the system.
### Data Details
`GET /users/username` is called when placing an order and returns a success ResponseEntity upon calling the endpoint (as that is the only possible outcome (200/OK)). The parameter is auto-injected by spring upon invoking the method. It injects the current user's session info which contains the username of the user that is logged in.
```json
{  
  "username": "username1",
}
```
### Return Codes
| HTTP Code | Status | Description |
|---|---|---|
| <div align='center'>200</div> | <div align='center'>OK</div> | Endpoint executed successfully. |
***