# Developer’s Guide 

The developer’s guide details how to setup, test, and run CoffeeMaker. 

## Import CoffeeMaker into Eclipse Workspace

If you cloned your repository using the command line then you will need to add a reference to the repository in Eclipse by adding a local repository in the Git Repositories view. 

In the Git Repositories view, select the Refresh button in the top level tool bar. Refreshing will update the Eclipse view of the repositories and should reflect the newly added repository. 

Once the repository has been cloned into Eclipse you will need to import your project into your workspace. To do this please follow the next steps very carefully: 

1.	Right click in the Package Explorer and select Import .. > Maven > Existing Maven Projects. 
2.	Navigate to the your repository location. 
3.	Select /CoffeeMaker/pom.xml
4.	Click Finish 

Make sure your project builds successfully, and if it doesn’t try restarting Eclipse and trying again. 

## CoffeeMaker Properties 

There is a properties file that needs to be set up in order for CoffeeMaker to interact with your database. Copy 

CoffeeMaker/src/main/resources/application.yml.template to CoffeeMaker/src/main/resources/application.yml.template and add your database credentials. Make sure that your credentials are correct and not to rename the file. 

## Run CoffeeMaker on Tomcat

To run CoffeeMaker complete the following: 

Right-click on the project and select Run As > Java Application, and the select CoffeeMakerApplication

Once the server is running, open your preferred browser and navigate to http://localhost:8080

## Set up an Account

**Staff:** Initially, our Application creates a basic staff role with the credentials: [Username: 'staff', Password: 'pass']. We currently do not have an Admin Role which supports adding new staff members in our Live web application. To do so:
1. Navigate to the source code in Eclipse.
2. Open the file 'SecurityConfig.java' 
3. In the configure method, enter the following code with your desired credentials: 
```
final User user = new User( "staff", passwordEncoder.encode( "pass" ), true );
if ( ur.findByUsername( user.getUsername() ) == null ) {
    ur.save( user );
}
```
4. Now just re-run your 'CoffeeMakerApplication.java' and you should be able to login with the newly created staff member.

**Customer:** The system doesn't automatically generate a customer account. To create a customer account, follow these steps:
1. Run the CoffeeMakerApplication.java program
2. Once greeted with the login page, click on the _'register'_ button.
3. Enter your credentials
4. Click register
5. Now you should be able to login using the credentials you registered with.

To use CoffeeMaker an account must be set up. On the login page there is an option to register for an account. Click on register and type in a username and password. 

## Run Tests

All of the tests can be run simultaneously by right clicking on the src/test/java folder and selecting Run As > Junit. 

If tests initially fail, or randomly fail then make sure to drop your schema through whatever database management system you are using and rerun the tests. 

## Run Maven Build

Maven is setup to run locally on your machine. It allows you to start testing what the build for CoffeeMaker will look like on GitHub Actions.

To Run maven build, follow these steps:
1. Drop Schema in MySQLWorkbench
2. Navigate to 'CoffeeMakerApplication.java' in eclipse.
3. Select 'Run As' and then select 'Maven Build...'
4. Once prompted with the pop-up, enter 'clean test checkstyle:checkstyle' as the goals
5. Select Run
…

## Push to GitHub 

Once the initial setup is complete and your CoffeeMaker program is working as it should locally, one team member should push the project to GitHub. Ensure that the project structure is correct before pushing to GitHub. Make sure to include any issue's in your commit message that are relevant to the changes you have made (if applicable).

## Share Project 

Once the project is pushed to GitHub the other team members should be able to clone the repository to their local machines and import the project to their workspaces.

## CoffeeMaker REST API Information 

During API Endpoint development, it can be useful to know that the requests are indeed going through to the backend and into the database.
We accomplished this through creating Test Files for our API Endpoints. In order to test an endpoint, ensure that the Test Class has a global MockMvc instance and an Autowired WebApplicationContext instance. After you have ensured that they exist in your test file, you can create test methods for any endpoint and perform sample CRUD operations at the specific endpoints using the perform method in the MockMvc instance. Below is an example of how a user may test logging in:
``` 
mvc.perform( formLogin( "/login" ).user( "username", "customer" ).password( "password", "pass" ) );
```
This statement uses the MockMvc instance's perform method to access the "/login" endpoint that is handled by spring security in order to authenticate users. To make endpoint requests to any other endpoints (other than authentication), run the following code in your test file as described above:
```
mvc.perform( post( "/api/v1/register" ).contentType( MediaType.APPLICATION_JSON )
                .content( TestUtils.asJsonString( user ) ) ).andExpect( status().isOk() );
```
Make sure to lead your endpoints with the base path of '/api/v1' following the name of the endpoint itself (in this case '/register').
Any Request Body parameters can be passed into the request in this portion of the statement: 'TestUtils.asJsonString( user )' (in this case a user object is being passed). Any Path Variables can be passed into the request via the endpoint itself. So for example, getting fulfilled orders, the endpoint requires a path variable of '1' or '0', indicating whether it is trying to receive fulfilled orders or unfulfilled orders. Here is an example statement of this scenario.
```
 mvc.perform( get( "/api/v1/orders/status/1" ) ).andExpect( status().isOk() )
                .andExpect( jsonPath( "$", hasSize( 0 ) ) );
```

This concludes testing different types of endpoints with different types of data being passed.
.... 

## Test Naming Conventions

Unit tests of the a corresponding class have the exact name as the class they're testing but with 'Test' appended to the end. Ensure that any test files are located in the src/test/java folder in their respective packages.

The test methods themselves have their own naming convention as well. The convention is as follows:
1. Include the name of the method your testing [ex. placeOrder]
2. Include the path of the method your testing [ex. placeOrderDuplicate]
3. Include whether the test method is testing a valid or invalid path [ex. placeOrderDuplicateValid]
.... 



