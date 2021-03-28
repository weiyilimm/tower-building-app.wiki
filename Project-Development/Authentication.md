# Authentication
`LoginSignup.cs` was the main script for Login & Sign Up functionality. `ForgotPassword.cs` was the main script for forgot password functionality. More details can be seen in the script, it is well commented. 

# Login
When a user click the start button, the username and password will be sent to server i.e. an [API Link](https://uni-builder-database.herokuapp.com/api/Auth/Login/). `createLoginUserJson` was used to convert the keyed in username and password into json format. Finally `PostRequest` method was used to send the created json string to the server. The server will send back a response code which indicate whether sign up successfully or not, e.g. `404` response code means fail authentication either username or password are wrong, `200` response code means login successfully.

# Signup
When a user click the register button, the username, email and password will be sent to server i.e an [API Link](https://uni-builder-database.herokuapp.com/api/Auth/SignUp/). `isEmail` method was used to check if the email is in the correct format. `createRegisterUserJson` was used to convert the keyed in username and password into json format. Finally `PostRequest` method was used to send the created json string to the server. The server will send back a response code which indicate whether sign up successfully or not, e.g. `500` response code means either email or username has been taken, `201` response code means sign up successfully.

# Forgot Password
The procedure is very simple.
- User key in email address, send it to the server
- If the email address is an existing user email address, move to OTP
- The server will send an OTP code to the email
- User key in the OTP and send it to the server
- If the OTP code is validated, user are allowed to key in new password and send it to server

To post an email address, `createEmailJson` method was used to convert the email into a json string format and a `PostRequest` method was used to send the json string to the server i.e an [API Link](https://uni-builder-database.herokuapp.com/api/Auth/Email/). The server will send back a response code which indicate whether the email exist in the database or not, e.g. `500` response code means email not found in the database, `200` response code means email found in database and OTP has been sent to the email.

To post an OTP, `createOTPJson` method was used to convert the email and OTP into a json string format and a `PostRequest` method was used to send the json string to the server i.e an [API Link](https://uni-builder-database.herokuapp.com/api/Auth/validateOTP/). The server will send back a response code which indicate whether OTP is correct or not, e.g. `401` response code means OTP code is wrong, `200` response code means OTP code is correct.

To post a new password, `createPasswordJson` method was used to convert the email, OTP and password into a json string format and a `PostRequest` method was used to send the json string to the server i.e an [API Link](https://uni-builder-database.herokuapp.com/api/Auth/resetPassword/). The server will send back a response code which indicate whether OTP is correct or not, e.g. `200` response code means the password has been successfully changed.

