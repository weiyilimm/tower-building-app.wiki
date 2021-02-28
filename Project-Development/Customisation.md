## Initial Design
##### Manipulating Objects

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
##### Adding Height