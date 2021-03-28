# UI Implementation

[[_TOC_]]

The whole user interface implementation was based on the wireframes. It has 8 core scenes which are Menu, Main, Clock, FriendList, LeaderBoard, ProfileXP, BuildingList and OtherWorlds. It has 9 building scenes for each individual building. This app consists of 17 scenes in total. 

## ResizableWindow
It is quite challenging to scale the game for all different screen size of phones.
Added `Canvas Scaler` component in canvas, with a `UI scale mode` of `Scale With  Screen Size` for all scenes. 
First, we need to deal with the height screen and then the width. It was set to Iphone XR screen size `828x1792 pixel` size as reference, because it has the skinniest screen width. The screen match was set to height, so it scales based on the height of the screen. We then make sure every game object fits perfectly in the canvas. Height is no longer a problem as the UI scales with the height. For width, as we choose a skinniest phone then we can expand the width for other larger width phone e.g. Ipad. Therefore, `stretch anchor preset` is used for every gameobject in the hierarchy in order to achieve this. It has been tested on most screen sizes e.g. Iphone4, Ipad, Iphone12 promax, Samsung galaxy note20 etc, and it is working perfectly. 

The game is built for portrait only and not landscape. The portrait orientation lock feature is not needed to implement, however it can be locked in `Edit -> Project Settings -> Player -> Resolution and presentation -> Default Orientation -> Portrait` when deploying into mobile. It can also be locked as portrait only in XCode when uploading in the apple App Store.

## Text Mesh Pro text

Used Text Mesh Pro text instead of normal text for all words, because Text Mesh Pro has much more sharp resolution than normal text in canvas.

A few fancy text were downloaded and imported to the project
- Go to [https://fonts.google.com/](https://fonts.google.com/) and download your favourite fonts 
- Unzip it and drag to `Assets/Fonts`
- Go to `Window->Text Mesh Pro -> Font Asset Creator`
- Drag the downloaded font into `Source font file`
- Click `generate Font Atlas` and `Save as`
- Viola the new fonts has been imported perfectly

## Icons
All PNG icons were created by Joe and were stored in `Assets/Materials`. In order to put it as an image in the button, all icons `Texture Type` were changed to `Sprite (2D and UI)`.

## Prefabs
Prefabs were used to avoid inconsistency and save time. It is located in `Assets/Prefabs`, it has 4 prefabs; Canvas, Footer, Friend and Participant. We can change the prefabs and it can be applied to all of the scenes that use the prefab. It can also be override by adding additional game object. Footer was used across all the scenes, canvas was used in all building scene, friend was used in the FriendList scene and participant was used in the LeaderBoard scene. In short, game object can be synced and be consistent by using prefabs.

## Footer
Used for `canvas` in every scene, it was implemented for the 4 core scenes. `Horizontal Layout Group` component was used to make sure all buttons were placed in horizontal position. `Content Size Fitter` was used to make sure it fitted in the minimum size with no empty space.   

The `ChangeClickImage.cs` script was created and stored in `scripts/UI`, it was put in every button in the footer to achieve switching to different scenes. All scenes were dragged and put into `File -> Build Settings`, the indexes beside the scene in each row showed the number of each specific scene which can be used as `SceneManage.LoadScene(index)` in the script. 

`Bottom Center` constraint was used to make sure it always stick to the bottom no matter what screen size the phone is.

## Internet Failure Detection
The game needs internet to receive data from the server and send data to the server. It was implemented in both script; `FailureInternet.cs` and `InternetFailure.cs`. 

Both script main functionality are the same but it was used in different purpose. The logic behind is using UnityWebRequest to get request from www.google.com, it will return errors when user is not connected with internet and hence return a popup to indicate internet failure. The will only get request from www.google.com and test internet connection when user press start button or the internet failure pop up. 

`InternetFailure.cs` is used to detect the user has loaded with internet when they press the start icons in the Menu scene.

`FailureInternet.cs` is used to detect the user internet status when they press any of the footer icons in all scenes. It trigger the detection method whenever user click the button. If they are not connected with internet, a internet failure panel will pop up to indicate user to connect to internet, it will only disappear after user is connected with internet. For FriendList and LeaderBoard scene, if user receives internal error means they are not connected with internet and a Internet Failure will pop up to indicate the user they are not connected with internet. 

## Main Scene & othersWorld scene
Both scenes are identical to each other, apart from customisation icon only available in main scene. The profile icon username and XP was shown by using the `ProfileIcon.cs` script. 

## Menu Scene
The main scene is a heavy scene and it will take sometime to load. So a loading bar is created, a loading bar is using a slide and the slide value will change based on the load progress. It's using `LoadSceneAsync.progress` to get the progress value. The progress value is from 0 to 0.9 from loading a scene. Activating the scene is from 0.9 to 1. Hence, unity can only get the value from 0 to 0.9, so `Mathf.Clamp01` is used to change the progress value from 0.9 to 1 i.e. to express it as a fraction of 1. It's better to inform user what the app is doing by implementing a loading bar.

## Stop Watch Scene
The timer is using two main scripts; `Clock.cs` and `StopWatch.cs`.

 `Clock.cs` uses `Time.deltaTime` to accumulate the time once the play button is clicked. A unity build in function `OnApplicationPause` was used to check whether the user has left the app and get the time when they left the app. Another `OnApplicationFocus` method was used to check if the user has came back to the app and trigger a `BackgroundTimer` method when user came back to the app. `BackgroundTimer` takes the current time when user came back to the app and substract the time where they left the app, finally add it into the `TimeCounted` variable. `Awake` method was used to make the script undestroyable so it can be run in the background while user switch to other scenes.

`StopWatch.cs` was responsible to show the`TimeCounted` attribute in the clock scene. It takes the `TimeCounted` attribute in the `Clock.cs` script and converted it into text and show it to the user. It also uses a static bool variable to indicate whether the start or stop button has been pressed, it was used across to the `Clock.cs`. If the start button was pressed, the methods in `Clocks.cs` will start, otherwise it will stop. `DropDown.interactable` was set to false when the start button was pressed which kind of like lock and the drop down cant be change when the timer starts. 

A `Drop Down` component was created for calculating time for specific subject to gain specific building XP. Subjects can be added in `Canvas/Dropdown`, font size can be changed in `Canvas/Dropdown/Label`, the drop down view size can be adjusted in `Canvas/Dropdown/Template`, each row width can be adjusted in `Canvas/Dropdown/Content` and `Canvas/Dropdown/Content/Item`

## Friend List Scene 
Friend List was created for user to find and add friend from global. In order to make a vertical friend list, `Vertical Layout Group` and `Content Size Fitter` component was added. `Vertical Layout group` adjust the spacing and padding between each row; `Content Size Fitter` makes sure the friend list is in perfect constraint layout. 

Add friend and Unfriend button can be change alternatively by using the `GameObject.SetActive` method in button component.

### Touch Scrolling 
A raw image object was created as background image in Canvas, and `Scroll Rect` and `Mask` component was added. `Scroll Rect` helps to achieve touch scrolling; `Mask` helps to show background size of friends but not all friends.

### Search Bar to find added friend
`Text Mesh Pro - Input Field` was created to let user type words. A erase button was created for user to cancel the input. In order to achieve this, `SearchErase` script was created and use a simple function Erase by replacing input to empty string. 

Dynamic search bar was implemented for better UI/UX. It was implemented as a `FilterUser` method in `Friend_API_v2.cs`. It loops through the Friendlist Transform which stores each individual user. A find method is used to find the NameText game object inside each user in order to compare to the input text from the search bar. Both NameText gameobject and input field text were changed to lower case before comparing. The most important part is here, a unity built-in function for string `Contains`. Based on the documentation, it was built from depth first search algorithm therefore it is relatively fast for searching. It was used to checked whether each individual user contains the input field text, if it contains show the user otherwise hide the user.

### Search bar to find global friend
It was implemented to find a non added friend based on the username of the user. It was a simplified version from the previous search bar, because it was not dynamically search. It will only show the relevant user after the user click the search button. 

It was implemented in `FindFriend.cs` script. Initially, it takes all the user details into a list. From looping all the user and compare it's username to the input field, if there's a user exist in the list then show the relevant user otherwise show the pop up which indicates no user has been found.

### Loading bar
The dynamic loading bar was shown when user wants to visit other people world. It was the same implementation that shown in the menu scene. It was implemented in `ViewOther.cs` script. 

## Leader Board Scene
Leader Board was created for user to see the ranking amongst all users. The scene is doing the same functionality as Friend List Scene.

## Profile XP Scene
By clicking the user icon in Main Scene, users are able to enter a specific XP code from friends to achieve more XP. It using a basic User Interface by creating few `Text Mesh Pro Text` and a Input Field for users to type XP code.

## Bulding List Scene
Building list was created to store all building scenes. The scene is using the Touch Scrolling feature which implemented in both Friend List and Leader Board scenes as well.

## 9 Building Scenes (Arts, BioChe, ComSci, Eng, Geo, Lan, LawPol, Main, PhyMath)
All the scenes were implemented in the same way to achieve consistency. 

#### Canvas 
In order to make the 3d building appear in the screen together with UI. Canvas render mode is set to `Screen Space - Camera` 

##### Back button 
`Canvas/Panel/BackButton`\
It simply returns to `BuildingList` Scene when it's being clicked. It is using `ChangeClickImage.cs` script. 

#### Buildings
`Canvas/Panel/BuildingModels`\
It stores the 3D buildings. All buildings' scale are not adjusted to avoid inconsistency from Main scene building because the appearance of the materials will be affected by the scale of building, hence the Y and Z axis of position of the building wad adjusted manually. Every building is attached to `Rotation.cs` script in order to achieve rotation of the building. It simply rotate the building by increasing the Z axis of rotation of the building. The rotation speed can be adjusted in the component. It was initially implemented with swiping rotation, however it did not detect and swipe in the correct rectangle box. Therefore, we changed to automatic rotation instead of touch swiping rotation.

`UnlockBuilding.cs` was also used to indicate when the user are allowed to change the building with their XP.

#### Materials 
`Canvas/Panel/Background/Materials/Matte`
`Canvas/Panel/Background/Materials/Metallic`
`Canvas/Panel/Background/Materials/Emissive`
`Canvas/Panel/Background/Materials/Gradient`
`Canvas/Panel/Background/Materials/Fancy`\
Each individual material has a primary colour and a secondary colour. User can scroll horizontally to find the most suitable materials. The buttons in Matte and Emissive are simply using the `Raw Image` component to adjust the color; While the buttons in Metallic, Gradient and fancy are using the PNG picture which are stored in `Materials/MaterialsImage`. In order to change the colour of the primary and secondary of the building, every buttons from materials are attached by a `ColorPicker.cs` script. Every button must drag the building into the meshRenderer of `ColorPicker.cs` script component. We can simply press ALT click to show up every component in the hierarchy, click the first button (`Canvas/Matte/PrimaryColors/ColorList/0000`) and press shift and click the last button (`Canvas/Fancy/PrimaryColors/ColorList/4091`), since we only need the buttons so press CTRL to deselect non-button component e.g. PrimaryColors, ColorList, finally we can key in the number of buildings in the scene in the component and drag the buildings from `Buildings/MeshRenderer` into the meshRenderer of `ColorPicker.cs` script component.

#### Buildings Selection
`Canvas/Panel/Background/BuildingList/Building`\
It has scrolling feature as well. The buttons use the raw image component to insert picture from `Materials/Buildings`. The building can be changed in the scene by using `GameObject.SetActive` method in button component.

#### XP Info Button
`Canvas/Panel/XPinfoPanel/`\
It shows the XP info of how much XP to get a specific material and also building. A `xpInfo.cs` script was used to trigger the pop up.

## Main Building Scene
Everything looks the same as other customisation scene apart from the buildings. A square box of 4 buttons is added to indicate which building to change. Each building contains of 4 different shapes in unity scene. The set active method is used for showing the specific building which is chosen by the user and hide other buildings. In order to change materials, a `whichBuilding` method `ColorPicker.cs` is used to determine which building the user has chosen to hold the specific building's MeshRenderer and change it's material. A up and down button is implemented to let the user increase or decrease a specific building. It is using `ChangeHeight.cs`. In order to change height, we also need to get which building has chosen from the user. By each increasing height, the tower scale is increased by 25; tower position is increased by 0.125; roof position is increased by 0.25. The ratio of towerScale:roofPosition:towerPosition is 200:2:1. The maximum height variable in `ChangeHeight.cs` can be changed to change the maximum height.

# Problems Experienced during development
## 3D buildings in UI
When I first inserted the building into unity, there was the problem with the UI and building. The building was looking very small in the UI. When I scaled up the building, it changed the appearance of the building's materials which leads to inconsistency between the appearance of building in UI and main scene. Later, I was told by Joe that we can adjust the position of the building to be located in front of the camera. Finally, the buildings are able to scale with the same size in the main scene and it can now be placed in the UI perfectly.

## Rotation 3D buildings
The feature is that users are able to swipe the buildings and make the buildings rotate to see the details. My first approach was to let the user swipe the building in anywhere in the app, it worked perfectly. After that, I created one rect which is an rectangle area to decide whether the touch is in the rectangle area. However, it did not work on Joe phone when he was trying to swipe in the app. Users were only able to swipe outside of the rectangle box. I tried to adjust the x and y position of the rectangle box, but it still did not work. We then decided to change the feature, the user are not able to swipe anymore. Instead, the buildings will now rotate perpetually. 

## Changing building colors in UI
My first approach was a simple but hardcoded script. I wrote every single method for all the colors in `ColorPicker.cs`, and attached the method in each individual color button in the UI. I found it very inefficient and time consuming to do for every single building scene. Instead, I change the whole script to be more efficient, it search through the buildings and put every building meshRenderer in an array. And the color methods have the parameter which make it to be efficient. The color will be determined based on the button name, and the script will be attached to every color button. I have tested it in unity and it works perfectly. And later we found that it did not work when it was deployed into android. There was a null reference error when we click on the button in the app. Me and Joe were trying so hard to solve the issue. We tried different method such as implementing a method Awake method to destroy the object, using `Debug.Log()` to see what is happening in each single line. However, it still did not work out. We then deleted the search functionality in the script and dragged the building manually in the unity inspector, and it worked perfectly in android. The problem that we had experienced was very weird, and we still couldn't find a perfect explanation for this. 