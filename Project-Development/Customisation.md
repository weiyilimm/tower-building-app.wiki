# Customisation

[[_TOC_]]

## Fundamentals

#### User_Data.cs
User_Data.cs is a script the is used to provide a persistant method for accessing the data a player requires to run the app.
###### Player Data
The player data is mainly used for storing the Username (which is displayed to the user on a couple of scene) and the UserID which is important as it is the main method for identifying the user in any API calls that are made to the backend.
###### Building Data
To store the data on the current users buildings a list named building_stats is used. This list contains five fields:
- primary_colour
- secondary_colour
- model
- building_xp
- height

Primary and Secondary colour store integer code representations of the Materials that will customise the different building models. Model again is a integer code that represents the users choice of building model for the given subject. Building_xp is an integer for the xp gained for the specific subject. Height is a field that represents the users chosen height when customising the buildings (note only the main building is able to change in height). In total there are currently 12 entries in this building_stats list. The first 4 represent the four towers of the main building, and the other 8 each represent 1 of the subject buildings.
###### Temp Data
There is an array of temp data that is used to store the players choices as they customise a building. Once the user is happy with their decision they click the confirm button in the scene and the data stored in this array is sent to the more permanent building_stats list.

#### CodeConverter.cs
Codeconverter.cs is a script that is used to provide a persistant method for retrieving data without the need to repeat multitudes of code.
###### subject_map
This dictionary is used to change a given subject name into the corresponding index that subject holds in the building_stats list in User_Data. This is required as when a user is customising a building in the menu, the wider app has no bearing on what this building is representing on a data level. The dictionary is used before applying the data in the temp variables to building_stats by reading the name of the current scene (which will be the name of a subject) which is given to the map which returns the index for the given subject in building_stats.
###### materials_map
This dictionary is used to change a given numerical code into the Unity Material object that will 'customise' the model. This is extremely helpful as it provides quick lookup of these Material objects. Each code is a 3 digit number for example; 003 -> Matte Red, 203 -> Emissive Yellow

## Materials
To customise a building model we access the models 'MeshRenderer'. In our instances, this is an array object where each index represents a different Material object slot for the model. To change the desired indexes of this array we iterate over the array and search the names of the attached Materials for the token '1' or '2' which indicate that it is the primary colour slot (1) or the secondary colour slot (2). Then using the materials_map dictionary outlined above, we use the code from building_stats for whichever building is in use and retrieve the correct Material. So that the custmisation works everytime, we take an instance of this Material as this lets us rename it without affecting other building models. We rename it to contain the search token '1' or '2' and then overwrite the index in the MeshRenderer array.

## Models
To change between building models a script on the main scene checks the current value in the given subjects Model field in building_stats. The script iterates over the number of models for the subject and the model whose index matches the value from the model field is set active, while the other models are made inactive.

## Height
To change the height of a main building tower the player uses + and - buttons to increment the height by steps of 1 from 0 to a maximum of 15. When the main scene is loaded and the height has to be displayed the 4 towers are first all set to the starting default heights. Then the value for the towers height is taken from the building_stats Height field and multiplies the scaling value to give the new scale for the tower. The value is then used again so that the roof of the tower can be re-positioned to correctly fit the new height of the tower.

