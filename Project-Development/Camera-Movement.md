# Camera Movement

[[_TOC_]]

## Original Mouse-input Implementation

Initially the camera movement was programmed to respond to mouse inputs. This was done due to not knowing how to connect a mobile device to use as an input in Unity at first. The idea was to try and program the core camera movements using inputs on a computer that were as similar to the planned phone inputs as possible, so it would be easy to transfer the code over to a program designed for mobile use later.

#### Unity Scene Setup
There are two main objects in the Scene that Matter for Camera movement. The "Main Camera", and an invisible object (in this project we used a sphere object). We call the invisible sphere object "Camera Object" in this scene. These two objects are grouped as one entity, with the Camera Object as the parent. We can think of this entity as the camera, with the Camera Object being in charge of the camera's position in the scene, and the Main Camera being in charge of its rotation (allowing it to stay in the same position but look around). The Main Camera has a script that attaches it's position to the center of the Camera Object. Any Script with the goal of changing the camera's position will only move the Camera Object (does not mess with Main Camera), and any Script with the goal of rotating the camera, only changes Main Camera's Euler Angles (does not mess with Camera Object). This allows me to cleanly control all aspects of movement synchronously, without angle/position changes interfering with each other.

#### Panning Inputs
On the phone the plan was to have a single finger swiping around the screen work for panning the camera across the map. On a computer a similar input would be holding the left mouse click down and dragging it across the screen. The three important stages of input to consider are...
1. Detection of initial left mouse click
   * We store the initial location of the click on the screen as the starting point/mouse's current position.
   * All locations (mouse positions) on the screen are stored in a Vector3 format (x,y,z). The mouse is positioned on a 2D plane, so the mouse position is stored in x and y, while z remains empty. The reasoning for storing 2D co-ords in a 3D vector was because I thought it would be easier to directly map the mouse inputs to the camera's 3D space if they were already stored in a 3D format.
2. Detection of the left mouse button being held Down
   * In order to determine mouse movement, we need the mouses previous location, and its current location. Movement on a 2D plane is calculated with the formula...
      * `Movement = previous location - current location`
   * The location of where the mouse button is while being held down is stored as the current input location.
   * This location is updated each game loop
   * Each game loop we take the current position from the previous game loop, and store it as the previous position. Then we store the current position for this game loop as the current position. These values are plugged into the movement formula to get the movement of the mouse. 
   * The mouse input is moving across a 2D plane (x,y).  In panning we only need to move the camera across the x and z axis (2D, even though the camera is in 3D space). This makes any 2D mouse movement easy to map to the camera movement. The calculated mouse movement (x,y), just changes the x and z co-ordinates of the camera by that amount (multiplied by a move-speed constant, due to movement across a screen not being that large in map space)
3. Detection of the left mouse button being un-clicked/let go of
   * This is important to allow me to patch up some not so optimal code. It's probably possible to program camera movement without needing to check when the user has stopped clicking.
   * Due to the way I programmed the code, it is necessary to reset the variable holding the current location to a null value after letting go of the mouse. If I don't, the program won't register the initial click position properly next time there is an input, and will use the last recorded current location as the starting point. This can cause the camera to jump large distances, as when the game loop updates the current position, the old position from the previous input may be a large distance away from the current input, making the program think there's been a large movement.
   * essentially, I use detection of the button being un-clicked as a way to cleanly finish the panning script. From click detection to un-click is one user 'movement'. The variables used to store movement are all reset to default values after each 'movement', turning many different inputs into one function.


#### Zoom Inputs
Programming Zooming functionality was done using Inputs detected from the right mouse being clicked (initial click detection, click hold, un-click). The plan for the phone is to detect when two fingers are on the screen, if they are moving towards each other (pinching) the camera zooms out, if they are moving away from each other, the camera zooms in. However, it isn't possible to have two mouse inputs on the screen at one time, so I used right click mouse inputs as a way to practice moving the camera along the y axis. 

- The zoom works much the same as the panning inputs wise, however we don't even store the mouse's 2D movement, just its movement across the y axis. Mouse movement in the y axis changes the camera's y axis movement. 

- I also programmed the camera so that it would stay between certain y bounds (wont go lower than y = 5, wont go higher than y = 25 for example). I made a function to do this which I kept as it works fine for keeping the camera within y bounds. However, I found a cleaner solution much later on near the end of the project when looking for solutions to keep the camera within appropriate x and z bounds.

- The camera is normally rotated at a 45 degree angle downwards (pitch), so it can look down on the buildings. I programmed the camera so its pitch angle is related to its current height (y position), the lower down the camera is, the smaller the angle. This is so that when the camera is next to buildings at a lower height it is looking straight at the building instead of down, and when it is higher up, it looks down to see the buildings (45 degrees).

#### Rotation Inputs
To implement basic rotation, I used keyboard inputs. This was just for basic testing about how rotation worked. Yaw Rotation uses the arrow keys as input (left and right). It rotates the camera around the z axis. However, we realised we want the camera to rotate in a circle around a center focus point, changing its position and yaw simultaneously, which this rotation script can't do. This makes it pointless to try to implement the current rotation script in the new script which uses phone inputs.

## Modifying The Program For Mobile
 - tracking fingers, pinch zoom etc

#### Panning Inputs
When transferring the code to the phone, implementing panning was the easiest as it was the most similar. There is a button in the app which decides which mode we are in. Once the program knows we're in pan mode, the code for panning is essentially the same as using mouse inputs, except for instead of detecting mouse click stages, it detects touch stages...
1. Detection of initial touch
   * The phone can detect more than one touch at a time, so when we only detect one touch, we use this for panning, the same as when we detected the initial click with computer inputs.
   * The code after detecting the first touch is the same as for detection of initial click
2. Detection of the touch moving (instead of left mouse button being held Down)
   * The phone keeps track of where each touch is while its moving (aka being held down)
   * The code after detecting the touch is moving is the same as for when the left mouse button was being held down
3. Detection of the touch being lifted off the screen (instead of left mouse button being un-clicked)
   * The phone can tell when the touch isn't on the screen anymore, and wraps up the code the same as it did with the mouse input being un-clicked

## Adding Rotation
 - mouse input implementation
 - rotate different amounts depending on zoom
 - changing to ray cast

## Implementing Rotation For Mobile
 - requires UI button to switch between
 - will the button change a global variable?
 - how it works