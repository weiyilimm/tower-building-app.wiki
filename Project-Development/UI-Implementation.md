# UI Implementation
The whole user interface implementation was based on the wireframes. It has 5 different scenes which are start, main scene, clock, friend list and leaderboard. It was built with an aspect ratio of 9:16 which was the most common aspect ratio for most of the mobiles. It came with a resizable window to fit all different range size of mobiles. 

## ResizableWindow

Added `Canvas Scaler` component in canvas, with a `UI scale mode` of `Scale With  Screen Size` for all scenes.

## Text Mesh Pro text

Used Text Mesh Pro text instead of normal text for all words, because Text Mesh Pro has much more sharp resolution than normal text in canvas.

## Icons

All PNG icons were created by Joe and were stored in `Assets/Materials`. In order to put it as an image in the button, all icons `Texture Type` were changed to `Sprite (2D and UI)`.

## Footer

Used for `canvas` in every scene, it was implemented for the 4 core scenes. `Horizontal Layout Group` component was used to make sure all buttons were placed in horizontal position. `Content Size Fitter` was used to make sure it fitted in the minimum size with no empty space.   

The `ChangeClickImage` script was created and stored in `scripts/UI`, it was put in every button in the footer to achieve switching to different scenes. All scenes were dragged and put into `File -> Build Settings`, the indexes beside the scene in each row showed the number of each specific scene which can be used as `SceneManage.LoadScene(index)` in the script. 

`Bottom Center` constraint was used to make sure it always stick to the bottom no matter what screen size the phone is.

## Stop Watch Scene
Stop watch was created as a main method of gaining EXP for students. Start, stop and save button were created with `StopWatch` script attached to it. 3 methods in the script, one for each button accordingly. It used a built-in function `Time.deltaTime` to simply get the seconds, simply divide it to achieve minutes and hours, convert it to string which can be shown in the screen. 

Start and stop button used a build-in function `GameObject.SetActive` for switching each other which help to improve the user experience. When start button is clicked, simply switch to stop button; when the stop button is clicked, switch to start button alternatively. 

## Friend List Scene
Friend List was created for user to find and add friend from global. In order to make a vertical friend list, `Vertical Layout Group` and `Content Size Fitter` component was added. `Vertical Layout group` adjust the spacing and padding between each row; `Content Size Fitter` makes sure the friend list is in perfect constraint layout. 

Add friend and Unfriend button can be change alternatively by using the `GameObject.SetActive` method in button component.

### Touch Scrolling in Friend List Scene
A raw image object was created as background image in Canvas, and `Scroll Rect` and `Mask` component was added. `Scroll Rect` helps to achieve touch scrolling; `Mask` helps to show background size of friends but not all friends.

### Search Bar in Friend List Scene
`Text Mesh Pro - Input Field` was created to let user type words. `
