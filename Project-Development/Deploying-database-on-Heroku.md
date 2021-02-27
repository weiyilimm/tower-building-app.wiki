# Deploying database on Heroku

We choose Heroku as the server because it provides free server for our testing purposes. Two things are needed in order to make the app works. First, a server which is a website for getting our APIs request from Unity to Database. Second, a PostgreSQL database which store all the database. Heroku has a PostgreSQL adds on which can connect to the server. 

## How to deploy springboot to Heroku?
1. Sign up an account for Heroku
1. Create an application
1. Go to the application->resources->Add-ons to find and add Heroku Postgres
1. After we add the Heroku Postgres,connect our springboot to the Heroku Postgre database instead of local host
1. Go to Heroku Postgres-> Settings-> View credentials, to get the credentials for Springboot
1. Copy the credentials to `src->main->resources->application.properties` and change the url, username, password
1. - Url = jdbc:postgresql://<hostname in Heroku>:<port in Heroku>/<database in Heroku>
1. - Username = User in Heroku Postgres
1. - Passsword = password in Heroku Postgres
1. Run it to see it builds successfully 

