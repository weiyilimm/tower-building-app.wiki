## Initial Design
##### Manipulating Objects
The first version of the demo consisted of a scene with a cube object which when buttons were pressed on the UI, would change colour by setting new RGB values for the cube, and also increase the size/dimensions by incrementing the scale of the cube in a single XYZ direction.

Iterating on this demo, the second version improved the colour changing so that instead of hard-coding RGB values into the scripts, now the buttons would be passed as objects to the function, which would then take the colour of the button from its properties and set the cube colour to match.

##### Modifying custom building models
In the third version, I had been given custom building meshes which allowed me to play about with changing individual meshes on a singular object. This worked by retrieving the array of meshes from the object, and indexing into the one you want to change (e.g mesh[0] was the walls of our custom building, which could then be changed using the colour swapping script from before)

The final version which was shown at the 11th Nov customer day included the ability to swap the custom building mesh to a different building mesh. This was achieved by assigning both meshes as 'children' of an invisible 'parent' object. This allowed me to apply a script to the 'parent' which simply chose which mesh to set as active when a button was pressed.

## Production Design
##### Dictionaries
There are three dictionaries; Subject_Map, Materials_Map and BuildingName_Map
- Subject_Map maps the names of the different subject scenes to an index integer which gives the list index for the specific building in building_stats
- Materials_Map maps our decided codes for each material to the actual Unity representation of the material. ie 003 -> Matte Red, 201 -> Emissive Blue
- BuildingName_Map maps the unique model codes to the name for the model. ie 111 -> Eisle, 52 -> PC Tower
##### User_Data -> building_stats
building_stats is a list where each entry stores the data associated with a single subjects building (primary colour, secondary colour, model number, height and building specific xp) In total there are currently 12 buildings; the four main building towers and eight subject buildings

## Subject Buildings
Once the decision was made to change to models Joe would create in Blender, we had to learn how to work with these custom models rather than the Unity generated Cube, Sphere, Cylinder ect.
##### Working with Materials
The first change to be made was the fact that we would need to change the materials in the models meshRenderer rather than before where the colour of the attached material was being changed. To do this the code reads the integer code from the primary and secondary colour fields in the building_stats list and passes these values to the Materials_Map dictionary to retrieve the correct materials. An instance is taken of these materials so the name can be changed to mark whether it is going into the primary or secondary slot. This is because some models have more than the two materials in their meshrenderers and the code needs to know how to identify which material to replace when the user updates the customisation choices.
##### Swapping models
Swapping models is done by looping through the list of models for each subject and checking its index. If this index matches the model code in the model value from building_stats then the correct model is selected so that is made active in the scene while the other models are made in-active

## Main Buildings
##### Multi-Tower Buildings
The largest challenge of the Main Building was the fact that it basically consisted of 4 Subject Towers in a single point. To correct this modified versions of the load_customisation scripts and model_switch scripts were created which were attached to a parent object that contained the models for each of the main building towers. This parent object is iterated over thereby accessing each of the towers and applying the customisation choices to them.
##### Adding Height
Another challenge of the main building was the fact that it contains a feature that the other buildings do not - it can change its height. To do this a new attribute was added to the building class  When the user has selected a height and the main scene is being loaded the towers are all reset to a known starting height and scale so that the change in height is done in a controlled way. Then the height value selected by the user is scaled to better fit the mainscene and applied to each tower. Then because of the way Unity does changes in scale the positions of the tower and roof have to be moved so that they match the position of the unmoving base part of the model