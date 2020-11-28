# UI Implementation
The whole user interface implementation was based on the wireframes. It has 5 different scenes which are start, main scene, clock, friend list and leaderboard. It was built with an aspect ratio of 9:16 which was the most common aspect ratio for most of the mobiles. It came with a resizable window to fit all different range size of mobiles. 

## ResizableWindow

Added **Canvas Scaler** component in canvas, with a **UI scale mode** of **Scale With  Screen Size** for all scenes.

## Text Mesh Pro text

Used Text Mesh Pro text instead of normal text for all words, because Text Mesh Pro has much more sharp resolution than normal text in canvas.

## Icons

All PNG icons were created by Joe and were stored in `Assets/Materials`. In order to put as an image for button, all icons `Texture Type` were changed to `Sprite (2D and UI)`

## Footer

Used for `canvas` in every scene, it was implemented for the 4 core scenes. `Horizontal Layout Group` component was used to make sure all buttons were placed in horizontal position. `Content Size Fitter` was used to make sure it fitted in the minimum size with no empty space.   

<!--
## Adding Buttons


## Implementing Custom Icons

## Scripting Buttons
-->