# Building Customisation
Cameron was initially tasked with implementing the basic functionality of the building customisation into the Unity project. 

## Experimenting with modifying standard geometry
The first version of the demo consisted of a scene with a cube object which when buttons were pressed on the UI, would change colour by setting new RGB values for the cube, and also increase the size/dimensions by incrementing the scale of the cube in a single XYZ direction.

Iterating on this demo, the second version improved the colour changing so that instead of hard-coding RGB values into the scripts, now the buttons would be passed as objects to the function, which would then take the colour of the button from its properties and set the cube colour to match.

## Modifying custom building models
In the third version, I had been given custom building meshes which allowed me to play about with changing individual meshes on a singular object. This worked by retrieving the array of meshes from the object, and indexing into the one you want to change (e.g mesh[0] was the walls of our custom building, which could then be changed using the colour swapping script from before)

The final version which was shown at the 11th Nov customer day included the ability to swap the custom building mesh to a different building mesh. This was achieved by assigning both meshes as 'children' of an invisible 'parent' object. This allowed me to apply a script to the 'parent' which simply chose which mesh to set as active when a button was pressed.

