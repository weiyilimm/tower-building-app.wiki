
[[_TOC_]]

# Deploying on Heroku

We choose Heroku as the server because it provides free server for our testing purposes. Two things are needed in order to make the app works. First, a server which is a website for getting our APIs request from Unity to Database. Second, a PostgreSQL database which store all the database. Heroku has a PostgreSQL adds on which can connect to the server. 

## How to connect Springboot to Heroku PostgreSQL instead of local host?
1. Sign up an account for Heroku
1. Create an application
1. Go to the application->resources->Add-ons to find and add Heroku Postgres
1. After we add the Heroku Postgres,connect our springboot to the Heroku Postgre database instead of local host
1. Go to Heroku Postgres-> Settings-> View credentials, to get the credentials for Springboot
1. Copy the credentials to `src->main->resources->application.properties` and change the url, username, password
1. - Url = jdbc:postgresql://<hostname in Heroku>:<port in Heroku>/<database in Heroku>
1. - Username = User in Heroku Postgres
1. - Passsword = password in Heroku Postgres
1. Run it to test whether it builds successfully 

## How to deploy Springboot to Heroku?
- Use Heroku Git to push the folder which contains maven file, pom.xml
- The method is for manually deploying to Heroku, so when you make a changes to the backend folder, it will not automatically deploy to Heroku. 
- A CI/CD automatically deploy to Heroku is a better options
1. Install Heroku Cli at https://devcenter.heroku.com/articles/heroku-cli
1. In command prompt, type `heroku login` to login to heroku account
1. Type `cd backend` to go backend folder
1. Type `git init` to initialize the file in order to push
1. Type `git add .` to add all files 
1. Type `git commit -m "Some word to describe"` to make a commit
1. Types `git push heroku master` to push to the server 
1. It will show whether the build is success or not
1. Viola, you can get the APIs request from the server

## How to use Gitlab Runner to help us automatically deploy to Heroku when a push is made?
- We need to register a GitLab runner which run on a docker container in virtual machine.
1. Go to Heroku Postgres to view the credentials and add it into GitLab `Settings->CI/CD->Variables`
1. Register a Gitlab runner as described in the deploying virtual machine wiki
1. Install docker on our virtual machine, ubuntu by following the steps https://docs.docker.com/engine/install/ubuntu/
1. Update the `.gitlab-ci.yml` file as the image shown below
![image](uploads/4dcc998f1cfd80b94eb90ca7a60f77e5/image.png)
1. Viola, the GitLab Runner will help you to deploy on Heroku for every push you made!

## How much does Heroku cost?
- Heroku is good for start-up and mid-size enterprise, it is straightforward easy to use. However, the downside is it is expensive compared to AWS. AWS is a more cheaper option but more complicated to use, it is often used by large enterprise. Here is the pdf which I have researched and send to customer for their future reference. [Heroku_Pricing.pdf](uploads/37a00ac3dc6111fdd804db5d1448f266/Heroku_Pricing.pdf)

# Problems experienced during development
As this is our first time using a server, we do not have much understanding about the server. Joe was the first who try to deploy to Heroku, he was experiencing some problems during deployment. The image show the build failure when we trying to deploy. I tried to rerun Maven with -e and -X command to see the full error and see what is happening. However, it points to other error which is vague and still not able to build successfully. After lot of googling, we find out that Heroku is not detecting which Java JDK version we using. We have to specify it, we then upload a `system.properties` file to indicate the JDK version that we using. Finally, we successfully deployed Springboot to Heroku.
![image](uploads/b9f4d98de20db44c429df4241bacd770/image.png)
