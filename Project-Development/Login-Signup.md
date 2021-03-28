# Login Signup
LoginSignup.cs was the main script for Login & Sign Up functionality. More details can be seen in the script, it is well commented. 

# Login
When a user click the start button, the username and password will be sent to server i.e. an [API Link](https://uni-builder-database.herokuapp.com/api/Auth/Login/). `createLoginUserJson` was used to convert the keyed in username and password into json format. Finally `PostRequest` method was used to send the created json string to the server.

# Signup
When a user click the register button, the username, email and password will be sent to server i.e an [API Link](https://uni-builder-database.herokuapp.com/api/Auth/SignUp/). `isEmail` method was used to check if the email is in the correct format. `createRegisterUserJson` was used to convert the keyed in username and password into json format. Finally `PostRequest` method was used to send the created json string to the server.


