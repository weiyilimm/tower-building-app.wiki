## General
To have the Unity side of the app interface with our database we are making use of the built-in UnityWebRequest library. This library supplies methods for generating the GET, PUT and DELETE requests we require. Below I have outlined the different requests and there uses grouped by their type.

## Users
The User group deals with any data stored on a single user such as all of their personal details and the data on each of their buildings.
##### CREATE
This is the type that will be called when a user first uses the app. Once they have filled in the sign up form their data (username, password, email) will be sent to the database where default values for both global_xp and each of their buildings will be generated.
##### GET
Using a UserID, this request returns all of the data related to that user. This request is primarily used when first logging into the app and also when returning to your own world after visiting a friend since the building data is overwritten at that time.
##### PUT/UPDATE
Using the UserID, this request sends the data stored about the user in the Unity App to the database so that it now holds the most up to date version and allows the user to quit the app and return later and continue from where they left off.

## Friends
The Friends group deals with any data related to the friends of the current user. This includes getting and displaying all of that users friends and allowing them to add and remove people from that list when looking at either the leaderboard or at their friendslist
##### GET
This request takes a UserID and returns a list made of entries of user data on each 'friend' that that user has
##### CREATE
This request sends the users ID and a second users ID to the database and creates a friendship between the two (this is more of a follow system in action, meaning the other user will not be made friends with the first user unless they select to do so as well)
##### DELETE
This request also takes a pair of user IDs, removing the friendship entry between the two users

## Leaderboard
##### GET
This request returns a list of all the database users which is displayed in the leaderboard. (The database side will handle pruning the list of users to a top 50 and send that top 50 in order to minimise load on the app code)