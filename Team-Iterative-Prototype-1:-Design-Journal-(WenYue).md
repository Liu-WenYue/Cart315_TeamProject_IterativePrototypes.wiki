## Game Description:

We decided to choose our last prototype (escape maze) to push it further.

In this game, the players have to escape from the harmful AI monsters and find the treasure. There are mysterious crates located around the maze, it contains special items and AI monsters. 

<br>

## Changes made since the last prototype:

**WenYue:**

**Maze Models**

-Refined the level 1 round maze (wider and fixed the gaps between the walls)

-Modeled the in-between plane (with a hole and a slope)

-Modeled the level 2 hexagon maze (harder than the round maze)

<br>

**UI**

-Redesigned the game start and game over interfaces

-Redesigned the layout for the main game scene

-Redesigned the minimap

-Refined the icons for the minimap

<br>
<br>

**Tiffany:**

**Special Abilities:**

-Debugged freeze monster ability

-Add health back to the player

<br>

**Sound Effects**

**Navmesh for the new maze models**

<br>

## Problems encountered:

We encountered some problems with GitHub when we were working on the prototype. We had conflicts even we were not working on the same scene, and we lost everything in the main game scene. So we decided to download the commit to create a new repository. After that, Tiffany and I decided to plan our time better for the next iterative prototype and we will be working on the project on different days. 

We also had problems with the in-between plane and the staircase (that connects the two maze). We tried multiple versions of the model to meet the requirements of the navmesh and had to change the staircase to a slope.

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

**2. Does the amount of information on the game screen affect the player's game experience?**

**3. How should we balance between the complexity and the interestingness of the game?**

<br>

## Survey questions for playtesters:

1. How do you find the instructions and manual guide on the start screen?

2. Is the minimap clear? Does it help you from escaping from the enemy and finding the treasure? Do you think it will make the maze too easy to solve if we display the maze map?

3. Do you think there is too much information on the screen (when the game starts)?

4. How do you find the maze and the environment? Were you able to reach level 2 of the game? How do you feel about the complexity of the maze?

5. Did you encounter any problem while playing the game?

<br>

## Notes from playtesting:

**Special Ability & its controls:**

-Most playtesters mentioned that the controls for special abilities did not work, and one playtester mentioned that the pick up was not very responsive as the player have to move around / reposition the FPS controller to pick up the special items.

-Most playtesters did not find any special items, and they were not sure how to use the items. One playtester said that he/she was able to find both potion and daikon, however, there was no chance for him/her to use special items as he/she powered through the maze.

<br>

**Minimap:**

-All playtesters think that the minimap is clear and helpful for them to look for the AI monsters. And most of them believed that it would better if we can display the actual maze on the minimap (since the inside of the maze is already so dark). 

-One playtester mentioned that he/she feels like the game is more appealing this way, however, it would make him/her feel way less anxious with the map.

<br>

**UI:**

-All playtesters think the start screen is clear and well laid-out. However, the description of the special items was not clear. And one of the playtesters mentioned that he/she preferred to have the icons displayed on the screen (the icons on the minimap).

-All playtesters think the amount of information on the screen (both start screen and in-game screen) is appropriate. However, one of them mentioned it would be helpful if we can include a sprite of the monster saying that it will kill you.

<br>

**Maze:**

-All playtesters think the maze was complex enough, and the darkness in the maze really made them feel lost. Moreover, some playtesters also mentioned that they felt like the player is a mouse in a giant maze.

-All playtesters liked the overall art style and the atmosphere of the game.

<br>

**AI Monsters:**

-All playtesters preferred to have more AI monsters with different behaviors.

<br>

**Player Speed and Camera Movement:**

-Most playtesters find the player speed and camera movement fine and mentioned that the current setting matches the characteristics of the player and game background. 

-One playtester mentioned that the player is too slow and he/she had to use sprint to achieve a faster speed all the time.

<br>

**Sound effects:**

-Most playtesters did not encounter any audio feedback except for the FPS controller integrated sounds. 

-Some of them suggested having a sound effect when the AI monster is approaching, the player is being attacked, when the health bar turned red, and background music.

<br>

## Reflection on the result of playtesting:

By asking detailed questions that focus on each different aspect, we had a more in-depth understanding of the shortcomings in our game. We will be working on the prototype based on all the feedback and suggestions received. Moreover, we will also plan our time to make sure to not encounter any conflicts this time.

On my side, I will still be focusing on the UI and environment. I will be exploring the UI animation feature and have clearer instructions about the gameplay. There were quite a few comments on the misunderstanding of the special items. So, I will be designing icons for each special item and arrange them at the side of the main game scene. The icons will be in three states: Not found, Collected (Ready to use), and Used. We are considering changing the keypresses to mouseclicks. Moreover, to help the players to better understand each special item, I am also thinking of adding some description panel when they collected the special item.

In terms of the minimap, I will be displaying the maze together with the character icons to help the players have a better understanding of the maze. Moreover, I am also thinking of adding some lights near the crates (containing AI monsters and special items), so the players will have an idea of where to find the special items.

On the other hand, I will also be changing the color/texture on the ground and maze to help players differentiate the edges of the wall. We may not add more lights in the maze as the darkness and the current atmosphere is what we are looking for.