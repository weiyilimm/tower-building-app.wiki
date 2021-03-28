The page concerns the projects backend development. Technologies, Structure, design decisions and more are covered here.

[[_TOC_]]

## Technologies and background

### Language and Framework
This database is built using a framework called **SpringBoot**. This framework uses Java and allows production level applications such as web apps or database back-end systems to be created entirely from the ground up. This can be regarded as the *Java equivalent of Django for python*. 

### Database
There are three levels to an application. Front-end (the customer facing code), database (where all persistent data is stored) and the back-end (the "joiner" between the front end and the back-end).

The database used in this project is **PostgreSQL**. This was due to the large amount of support available as well as it's syntax similarity to other SQL based databases such as MySql.

### Data Access Mechanism 
A mostly agreed on concept of back-end design is that **all the logic happens in the back-end**. The front-end and database should only exist to give requests and store results respectively.

That means we must not only be able to access the database (which remember is a completely separate technology which almost always uses a different language) but also choose whether to send an item in to begin with. For example instead of sending data that violates a foreign key restriction and then relying on the database to throw an error, the back-end runs it's own checks and sends viable data.

In order to do this, we use a **technology called a hibernate** which allows us to directly access and manipulate  the database using it's inbuilt methods (dependency injectors). 
 


## High Level Structure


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

