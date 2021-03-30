The page concerns the projects backend development. Technologies, Structure, design decisions and more are covered here.

[[_TOC_]]

## Technologies and background

### Language and Framework
This database is built using a framework called **SpringBoot**. This framework uses Java and allows production level applications such as web apps or database back-end systems to be created entirely from the ground up. This can be regarded as the *Java equivalent of Django for python*. 

### Database
There are three levels to an application. Front-end (the customer facing code), database (where all persistent data is stored) and the back-end (the "joiner" between the front end and the back-end).

The database used in this project is **PostgreSQL**. This was due to the large amount of support available as well as it's syntax similarity to other SQL based databases such as MySql.

### Data Access Mechanism 
All the data in the database should be viewed/modified using the in App API's. The main exception to this rule
is deleting a user. This should be done by your DBA (database adminstrator). Instructions on how to do are at the bottom of the wiki.



## Structure
Application code is stored in the`com.example.towerbuilderspring` within the `main` folder. This is where the all the actual programming is done.

Code for the test suite is store in the `test` folder. Currently there are no application tests however all relevant unit tests have been written and well documented and should be used to understand the possible output paths of each function

Global configuration files (such as where the database is hosted, what port is it running on, which email to use for automated emails) and all stored and set in `application.properties` which lies within `backend\src\main\resources\' 

Finally `pom.xml` contains all the external libraries that are being used (and hence need to be downloaded). This is a maven file that needs to be run before the first time you run the application to make sure you install the necessary dependencies.

### Application Code
There are 3 main folders `controller` `model` `repository`. Within these are all of the backends tables and how they are to be accessed via unity (API)

#### Model
This is where all of the tables are defined. Each table is it's own separate class (for example Users) and it's columns and keys are defined within it.

#### Repository
Each model has it's own respective repository. This is where all of the methods to access that particular table are defined. Here if have made sure that each repository extends `JpaRepository`. This means all of the CRUD methods are available implicitly  (such as search by primary key) without having to be manually defined.
In here you may see some additional methods (e.g. `Users findByUserName(String name)`). These are custom methods to make searching easier.

#### Controller
This contains all the REST API endpoints (i.e. the urls that unity will call to access the data). This is where bulk of the coding is expected to take place after the handover. 
Here each url is mapped to a  function containing the type of request (GET, POST and PUT) as annotation and the actual logic in body of the function. 

Currently there are 3 Controllers, 2 for the two main tables (`UserController` and `FriendController`) and one to deal with authentication `UserLoginController`.

The remaining two folders are `config` and `service`.

#### Service
This contains all the helper functions for the codebase. Here you'll find all the user athentication logic (including creating the OTP and encrypting and decrypting it) as well as the where the email is actually built.

#### Config
This contains the starter code in order to allow implementation of JWT authentication down. While this is recommended from a security point of view, it does not effect any of the functionality of the app and can hence can be ignored until it decided to implement the feature.

## Basic How to Guide
Springboot is a large framework which has it's own syntax, programming style and structure. Hence we would recommended studying it before making/adding any major modifications to the codebase. 

However in the interest of preventing code of being worked due to fear of breakage here are some common questions and how to solve them.

#### Where do I add a new feature?
If you want to add a new feature (for example you want to add a randomly generated xp code to be distributed to users) you most likely will be modifying the `Users table`. This means that your function should be placed in the `UserController` class. There are very few cases where this does not apply.

#### How do I add a new table?
By convention, you would add a class to the models folder and annotate the it with @Entity. Then you would go on to define the attributes (which represent the columns). A good example of this is the `Users` table. It is simple and contains all the basic components required to get a table up and running.

#### How do I add a new column to the table?
Each column in is represented as an attribute in a class. In order to add new column you simply need to add a new variable and declare its type. This also is the same way you can *remove* a column from the table

However it advisable to avoid modifying the tables in the database as much can. This is because it is possible to damage or corrupt one or more tables accidentally which may lead to the entire user base losing their data.

If modifications are required, please make sure the database is properly backed up.



 




# Heroku username & password
- uni.builder17@gmail.com
- UniPSD#17Builder

# How to change data in Database?
- Download a user friendly database GUI, pgAdmin4 from https://www.pgadmin.org/download/
- Open the pgAdmin4, click `Add New Server` from dashboard
- Key in the credentials from [HERE](https://data.heroku.com/datastores/57f58b0a-5d27-4292-95cd-eadd01859eaa#administration)
- `General->Name` = any name that you would like to call 
- `Connection->Host Name/Address` = `Host` in the Heroku Credentials
- `Connection->Port` = `Port` in the Heroku Credentials
- `Connection->Maintenance database` = `Database` in Heroku Credentials
- `Connection->Username` = `User` in Heroku Credentials
- `Advanced->DB restriction` = `Database` in Heroku Credentials
- You can see the tables by double clicking the database and go to `database->schemas->tables` 
- If want to update a specific user or building manually, go to `Tool-> Query tool`, type in the SQL query

