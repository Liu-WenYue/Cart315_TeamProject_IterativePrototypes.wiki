## Game Description:

We decided to choose our last prototype (escape maze) to push it further.

In this game, the players have to escape from the harmful AI monsters and find the treasure. There are mysterious crates located around the maze, it contains special items and AI monsters. 

<br>

## Changes made since the iterative prototype 1:

**WenYue:**

**Minimap**

-Added lights on crates so the players know where are the special crates located.

-Displayed zoomed-in maze map on the minimap

(Problem encountered: Level 1 and level 2 maze are not on the same level, the minimap displayed on level 2 is more zoomed in and part of the level 1 maze was covered by the in-between plane. I moved the in-between plane and the level 2 maze further from level 1 maze, and I was also thinking of creating another minimap camera for level 2. However, I thought the current camera made the level 2 harder to solve as the player see less of their surroundings, so I decided to leave as it is.

<br>

**UI:**

-Made the game start instruction animation (Assets were created in Illustrator and animation is done in After Effects)

-Redesigned the layout for the main game scene

-Designed the icons for special items

-Refined the game start screen

-Refined the main game screen layout

-Refined the game over_win screen background

<br>
<br>

**Tiffany:**

**Special Abilities:**

-Potion and Shield

-Coding for switching icons' states

<br>

**Sound Effects and Background Music**

<br>


## Free Assets used for the environment:

-2D maze generator

http://www.mazegenerator.net


-Minimap

https://www.youtube.com/watch?v=a6GquxRUHD0


-TextMesh Pro by Unity Technologies

https://assetstore.unity.com/packages/essentials/beta-projects/textmesh-pro-84126


-Generic Low Poly Pack by Mella Via

https://assetstore.unity.com/packages/3d/environments/generic-low-poly-pack-141077



-FREE Skybox Extended Shader by BOXOPHOBIC

https://assetstore.unity.com/packages/vfx/shaders/free-skybox-extended-shader-107400



-Health System

https://www.youtube.com/watch?v=9W0xLonwbLo

<br>

## Design questions:

**1. What makes a successful game user interface?**

**2. Does the amount of information on the screen affect the player's game experience?**

**3. Does animation better illustrates information than just images and texts?**


<br>

## Survey questions for playtesters:

1. Did you encounter any problem?

2. How do you find the instructions animation? Is it too fast or too slow? Were you able to get all the information?

3. How do you find the minimap?

4. How do you find the icons menu? Were they clear?

<br>

## Notes from playtesting:

**Bugs encountered by playtesters:**

-One playtester said that the bunny would not go after the daikon.

-One playtester said mentioned that there is a gap in-between the level 1 maze and the in-between plane.

-One playtester mentioned that there is once the rabbit passed by daikon without doing anything.

<br>

**Instruction Animation (at Start Game):**

-Most of the playtester mentioned that the animation is too fast, and they missed some of the info. 

-Some playtesters suggested that we can include a next button on the video player, and give players the choice to close the instruction page at any preferred time. 

-One playtester also suggested that we may start the animation after clicking on the game start button.

<br>

**Minimap:**

-All playtesters find the minimap very clear and helpful this time.

-One playtester mentioned that he/she disliked the maze map to be in 3d, it may give the enemies a chance to hide in the shadows of the walls on the map.

<br>

**Music:**

-Most playtesters find the background music and the sound effects are in good balance. 

-Some of them mentioned that the low health sound and the pickup sound is a little bit too loud.

-One playtester mentioned that the player was not able to jump, but there is a sound effect of jumping. (The jumping is subtle, and it allows the players to climb up the slope.)

<br>

**Special Items and UI icons:**

-Most of the playtesters had no problems with the shield and potion, but there were some bugs with the daikon.

-The UI icons were helpful when players are not sure what they just picked up.

<br>

**Additional Feedback:**

-The player speed is a bit slow and the player has to press w for a long time when there is a long hallway. One playtester suggested that we may include an auto walk button in the game.

-One playtester said that the textures on the floor look a bit out of place, as it is the only mesh that has texture on it. And one playtester also mentioned that it would help to keep things fresh by also adding a different texture on the walls.

<br>

## Reflection on the result of playtesting:

We will be making our final adjustments this week. We will only be fixing the minor issues in the game since there is not much time left and we will not have any more feedback.

In this final adjustment, I will still be focusing on the UI components:

**Starting Instruction Animation:**

-I will be slow down the animation and leave more time at the end of the animation.

-I will be trying to add the "Next button" / "Close button" for the video player.

-I had problems of showing the video player in the browser with the WebGL build, the video player component displayed a black screen while the other elements were fine. However, the PC build displayed the video without any problem. After discussing this issue with the professor, he suggested that the URL video source may solve the issue, but it requires us to upload the video animation to a server directly. We will be doing some tests for this part, and if it is not working, we will be submitting the PC builds for our final submission.

<br>

**Minimap:**

-I will change the maze in the minimap from 3d to 2d.

<br>

**Texture:**

-I will also be tuning down the floor texture to make it blend better with the rest of the environment.

<br>
<br>
<br>

And for Tiffany, she will be debugging the daikon and changing the volume of the sound effects.

<br>