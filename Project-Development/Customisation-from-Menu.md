## Initial design
To get the customisation of buildings from a menu three main changes had to be made.
1. We needed a new interface for the menu
2. We needed a way for data to persist between scenes in the app

#### New UI pages
To get the feature up and running I initially created bare-bones versions of the UI which contained a set of fives colours for both the primary and secondary choices. Each building currently has its own scene in the app however it should be possible to have a single scene which updates with the data of the chosen subject/building.

#### Persistant data
The biggest challenge was getting data to exist after the scene it is on is changed as standard Unity precedure is to delete all data then reload when/if the scene is visited again. To get around this issue, I created a new C# class to contain all of the User/Player information such as username, xp and details on their chosen customisation options. This class is attached to a game object at the very start of the game and given a flag to say that it should not be deleted when changing scenes. This allows us to reference it in any scene of the app, and so when it comes to customisation, in the menu we can update the given codes for each building, and then when we return to the main screen, the buildings can simply check their corresponding entry and adapt their appearence according to the data in the class.

## Updates to work with new materials
While the above approach did work, it still had a couple of ways in which it needed to adapt and some ways it could be improved.

#### Materials not colours
One of the main things that needed to change was the fact that all customisation upto this point had been through changing the colour of the basic unity material whereas we want to change the material entirely so that we can add different effects and such. To do this a couple changes had to be made to the code. Firstly due to the nature of Unity when accessing the materials of an object you only ever see a copy of them, therefore you are able to update them but if you try to change them the project does not update and the old material stays during execution. Therefore you first must created a new array of materials then tell the object/building to use that array instead of the previous one and then the building will change materials correctly.

#### Dictionaries
To improve the customisation, I implemented the use of dictionaries so that we can create a code system that means we need only store integers in our database which when passed to a dictionary tell us the correseponding material or building ect. To do this an identical approach to the C# class is taken, with an empty object with the do not destroy flag created at runtime which contains the code for the dictionaries. The main dictionary for mapping the codes to the materials is built by looping though the materials in the Unity folder and adding them using a known code system (see materials wiki page), there is also a second dictionary used to map the building names to a known index in the Users list of buildings.