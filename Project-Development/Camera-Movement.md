# Camera Movement

## Original Mouse-input Implementation
 - initial panning (and zoom? cant remember if this was in original program)

Initially the camera movement was programmed to respond to mouse inputs. This was done due to not knowing how to connect a mobile device to use as an input in Unity at first. The idea was to try and program the core camera movements using inputs on a computer that were as similar to the planned phone inputs as possible, so it would be easy to transfer the code over to a program designed for mobile use later.

#### Panning Inputs
On the phone the plan was to have a single finger swiping around the screen work for panning the camera across the map. On a computer a similar input would be holding the left mouse click down and dragging it across the screen. The three important stages of input to consider are...
1. Detection of initial left mouse click
   * We store the initial location of the click on the screen as the starting point.
   * All locations (mouse positions) on the screen are stored in a Vector3 format (x,y,z). The mouse is positioned on a 2D plane, so the mouse position is stored in x and y, while z remains empty. The reasoning for storing 2D co-ords in a 3D vector was because I thought it would be easier to directly map the mouse inputs to the camera's 3D space if they were already stored in a 3D format.
2. Detection of the left mouse button being held Down
   * The location of where the mouse button is while being held down is stored as the current input location.
   * This location is updated each game loop
   * In order to determine how to movement, we need the mouses previous location, and its current location. Movement on a 2D plane is calculated with the formula...

`Movement = previous location - current location`
   * The mouse input is technically moving across a 2D plane (x,y) so it isn't neccessary to store it in a Vector3, however the reason for using a Vector3 (x,y,z) to store mouse input is so the (x,y) movements of the mouse could immediately be mapped to moving the camera across 3D space (x,y,z). In panning we only need to move the camera across the x and z axis, so any movement recorded in they (x,y) space in the mouse input, just changes the x and z co-ordinates of the camera by that amount (multiplied by a movespeed constant, due to movement across a screen not being that large in map space)
3. Detection of the left mouse button being un-clicked/let go of


#### Zoom Inputs



## Modifying The Program For Mobile
 - tracking fingers, pinch zoom etc

## Adding Rotation
 - mouse input implementation
 - rotate different ammounts depending on zoom

## Implementing Rotation For Mobile
 - requires UI button to switch between
 - will the button change a global variable?
 - how it works