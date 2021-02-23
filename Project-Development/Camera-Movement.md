# Camera Movement

[[_TOC_]]

## Unity Scene Setup

There are two main objects in the Scene that Matter for Camera movement. The "Main Camera", and an invisible object (in this project we used a sphere object). We call the invisible sphere object "Camera Object" in this scene. These two objects are grouped as one entity, with the Camera Object as the parent. We can think of this entity as the camera, with the Camera Object being in charge of the camera's position in the scene, and the Main Camera being in charge of its rotation (allowing it to stay in the same position but look around). The Main Camera has a script that attaches it's position to the center of the Camera Object. Any Script with the goal of changing the camera's position will only move the Camera Object (does not mess with Main Camera), and any Script with the goal of rotating the camera, only changes Main Camera's Euler Angles (does not mess with Camera Object). This allows me to cleanly control all aspects of movement synchronously, without angle/position changes interfering with each other.

## Original Mouse-input Implementation

Initially the camera movement was programmed to respond to mouse inputs. This was done due to not knowing how to connect a mobile device to use as an input in Unity at first. The idea was to try and program the core camera movements using inputs on a computer that were as similar to the planned phone inputs as possible, so it would be easy to transfer the code over to a program designed for mobile use later.

#### Panning Inputs
On the phone the plan was to have a single finger swiping around the screen work for panning the camera across the map. On a computer a similar input would be holding the left mouse click down and dragging it across the screen. The three important stages of input to consider are...

**1. Detection of initial left mouse click**
   * We store the initial location of the click on the screen as the starting point/mouse's current position.
   * All locations (mouse positions) on the screen are stored in a Vector3 format (x,y,z). The mouse is positioned on a 2D plane, so the mouse position is stored in x and y, while z remains empty. The reasoning for storing 2D co-ords in a 3D vector was because I thought it would be easier to directly map the mouse inputs to the camera's 3D space if they were already stored in a 3D format.

**2. Detection of the left mouse button being held Down**
   * In order to determine mouse movement, we need the mouses previous location, and its current location. Movement on a 2D plane is calculated with the formula...
      * `Movement = previous location - current location`
   * The location of where the mouse button is while being held down is stored as the current input location.
   * This location is updated each game loop
   * Each game loop we take the current position from the previous game loop, and store it as the previous position. Then we store the current position for this game loop as the current position. These values are plugged into the movement formula to get the movement of the mouse. 
   * The mouse input is moving across a 2D plane (x,y).  In panning we only need to move the camera across the x and z axis (2D, even though the camera is in 3D space). This makes any 2D mouse movement easy to map to the camera movement. The calculated mouse movement (x,y), just changes the x and z co-ordinates of the camera by that amount (multiplied by a move-speed constant, due to movement across a screen not being that large in map space)

**3. Detection of the left mouse button being un-clicked/let go of**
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

#### Panning Inputs
When transferring the code to the phone, implementing panning was the easiest as it was the most similar. There is a button in the app which decides which mode we are in. Once the program knows we're in pan mode, the code for panning is essentially the same as using mouse inputs, except for instead of detecting mouse click stages, it detects touch stages...

**1. Detection of initial touch**
   * The phone can detect more than one touch at a time, so when we only detect one touch, we use this for panning, the same as when we detected the initial click with computer inputs.
   * The code after detecting the first touch is the same as for detection of initial click

**2. Detection of the touch moving (instead of left mouse button being held Down)**
   * The phone keeps track of where each touch is while its moving (aka being held down)
   * The code after detecting the touch is moving is the same as for when the left mouse button was being held down

**3. Detection of the touch being lifted off the screen (instead of left mouse button being un-clicked)**
   * The phone can tell when the touch isn't on the screen anymore, and wraps up the code the same as it did with the mouse input being un-clicked

An additional feature added to panning was the speed the camera pans at based on its y position (height). This was done after I added zoom functionality. The higher the camera is, the faster it moves (due to being able to see more it feels like its panning very slowly at a higher height if the pan speed stays the same).

Another addition feature added was done using a Mathf function called clamp, that I used clamp the camera within specified map bounds. The program detects where the camera is going to move to. If that point is outside of bounds, Mathf.clamp keeps the camera in bounds. This function is also used in Rotation mode just to make sure that a user can't use rotate to get outside of map bounds.

#### Zoom Inputs
The idea is that we should be able to adjust the camera height (zoom) in both pan and rotate modes. The code for zooming once again is the same as with computer inputs (has restrictions on max/min heights, and camera angle changes depending on height) however, the way we find how much it's zoomed in or out isn't as simple. On PC it used a single input, and the zoom changed based off how much that input had moved vertically on the screen (2d space). On phone, we wanted to be able to detect two touches (on the screen in 2d space), zoom in when the touches get further from each other (un-pinch), zoom out when the touches get closer to each other (pinch). I was able to implement this by detecting...

**1. Initial touch point of both touches**
   * I made a function to find the distance between two points, we set this distance as the start distance between the two fingers.

**2. Positions of two fingers after moving**
   * I use the distance function here again, and compare it to the start distance. If the distance is greater, zoom the camera in (and vice versa). After this we set the new distance as the start distance (so it only zooms once, and doesn't keep zooming forever). The process repeats if either of the fingers move on the screen again.

**3. If either finger has been removed from the screen**
   * This is so we can seamlessly transition back to pan/rotate mode, and reset their initial variables properly. For example, pan messes up if it doesn't detect an initial touch. If we hold on with one finger after zooming, there won't be a detection of initial touch, but pan will detect a singular moving touch and try to pan, causing an initial jump. We fix this by setting the initial touch point to the last known zoom point of the touch that's held down.

#### Rotation Inputs
The plan is that if the program is in rotation mode, it uses the same one touch input as pan mode. When we swipe the touch across the screen, the camera should rotate around the point directly in-front of it. When bringing the code over to use phone inputs instead of mouse, we implemented it so that when in rotation mode, it detects all the touches, however doesn't do anything (as we hadn't implemented rotation using computer inputs yet). The important part is that in rotation mode, it doesn't use the touch inputs to pan.

## Finalizing Rotation
 - **some context:** There is a UI element that allows users to switch between rotate and pan mode (as both pan and rotate mode use the same inputs). The program moves the camera according to which mode its in. The variable being changed is a global boolean variable (true if in pan mode, false if in rotation mode).

#### Initial Implementation
   * At first the program detected when it was supposed to be in rotation mode, found a point that was a hard-coded distance from the camera, and would rotate around that point based off how much the user moved a single finger across the screen. The inputs are the same as for panning, it just rotates around a point by the amount the finger moves instead of panning. This obviously was not good enough, as the point the camera rotates around could be under the map if the camera is really low down etc. so we needed to find a better way to get a point to rotate the camera around.

#### RayCast hit point detection
   * **Basic RayCast Implementation:** After playing around with RayCast hit point detection, I found that if we added a mesh collider to any object in the scene, a Ray would be able to detect it if it passed through the object. So after making all the models on the map have a mesh collider, I projected a Ray out from the center point of the camera to detect the first point on the map directly in front of the camera. We use the same inputs as in the Initial Implementation to allow the user control over how much they rotate.
   * **Staying within map-bounds:** As mentioned earlier when implementing panning on the phone, we need the camera to stay within map bounds. As the camera is moving in a circle around the center point, it could rotate outside the map, so I applied the same Mathf.clamp function to ensure the camera can't move outside of specific x,z ranges, and will instead change the center point if the camera tries to do this.
   * **Adding visual guides:**
      * **Center point dot:** In order to make it more visually clear to the user what was happening when the camera is rotating. I added a little dot which appears on the point the camera is rotating around when in rotation mode. This dot only appears on the terrain and will not appear if the camera detects that it is focusing a building...
      * **Rotating around buildings:** If the ray detects it has hit one of the building objects on the map, the rotation point is set to the center point of the building model, so instead of the user using the dot as a visual guide for rotation, they can use the building (also much nicer for inspecting your buildings).
