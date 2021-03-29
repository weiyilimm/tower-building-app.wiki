## General
To have the Unity side of the app interface with our database we are making use of the built-in [UnityWebRequest](https://docs.unity3d.com/ScriptReference/Networking.UnityWebRequest.html) library. This library supplies methods for generating the GET, PUT and DELETE requests we require. Below I have outlined the different requests and there uses grouped by their type.

## USERS
The User table deals with any data stored on a single user such as all of their personal details and the data on each of their buildings.
##### REGISTER_USER
This is the type that is be called when a user first uses the app. Once they have filled in the sign up form their data (username, password, email) will be sent to the database. Once the request is received and the user is created, then a dummy login attempt is made, meaning that the username and password are sent to the database so that the server will return the associated userID. With this ID we can then construct requests for generating a set of buildings for the new user, as such a request is made for each building and the registration process is done.
##### LOGIN_USER
Using both Username and Password, this request returns all of the data related to that user. This request is used when first logging in as it contains the required authentication measures in the backend.
##### GET_USER_BUILDINGS
Using the UserID, this request returns all of a users data, including all of their building data. It is called whenever a user visits the world of a friend to retrieve the customisation choices of this other player. It is also called when the user returns to their own world since the data must be restored.

## FRIENDS
The Friends group deals with any data related to the friends of the current user. This includes getting and displaying all of that users friends and allowing them to add and remove people from that list when looking at either the leaderboard or at their friendslist
##### GET_FRIENDS
This request takes a UserID and returns a list of the players that the user is friends with.
##### CREATE_FRIEND
This request sends the users ID and the ID of the selected player to the database and creates a friendship between the two (this is more of a follow system in action, meaning the other user will not be made friends with the first user unless they select to do so as well)
##### DELETE_FRIEND
This request also takes a pair of user IDs, removing the friendship entry between the two users. The user is not immediately removed from the friends list, instead the button next to their name changes to allow the user the change to remake the friendship in case it was deleted accidentally. If a friend is removed then they should only disappear from the friends list once the scene is reloaded

## LEADERBOARD
##### GET_USERS
This request returns a list of all the database users which is displayed in the leaderboard. Each user is checked against the friends list of the current user and this means the add/delete friend buttons can be set to the correct state. If a user sees their own name they have no options to add/delete themselves as a friend. 