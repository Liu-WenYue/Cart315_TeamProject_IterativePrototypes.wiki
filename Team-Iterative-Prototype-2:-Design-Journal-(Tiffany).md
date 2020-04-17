# Design journal for team iterative 1 - 14/04/2020
### Pre-Playtesting 

## Thought process on how the previous playtests from iterative 1 impacted this second iterative. 

Recall the initial combinations of our individual prototypes:

### From each of our individual prototypes

* From my individual prototype: AI enemy character that is looking for a destination. However, instead of looking for the win, it chases the player. 

* From Wenyue's individual prototype: Escape room that has become an inverted maze escape (instead of escaping the maze, player has to find the inner escape inside the maze - which is shown as a treasure chest). 

### From Team Prototype 3
* We previously added a mini-map to help the player navigate the maze and track the distance from the AI enemy to them, as well as a daikon that would slow down the enemy AI. 

* Our initial aim was to create a beautiful yet stressful inverted escape maze game. I focused on addressing the balance between the enemy AI and the player last prototype to this first iterative. 

### From iterative 1 

We implemented adjustments on different components of our game based off of our feedback:

Wenyue: 
* Adjustments to the mini-map, making it more zoomed in as well as enabling the layout of the maze. 
* Designed and added UI icons on the side with different state (not found, active, used), with respective letters to indicate which button to press in order to use the respective items. 
* She included an animation to better explain how the game and the controls inside work. 
* Tweaked the overall Start scene. 

Tiffany:
* Wrote, composed and produced all scene's themes in a cohesive(a total of 4) that can be heard when the player loads a certain scene. The melodies are made to match the cute yet scary atmosphere the game has.
* Added additional audio feedback regarding the players actions: pickup, drop, in use (shield). 
* Added additional audio feedback regarding the AI monster: the player is notified when the enemy is at a certain closing distance to the player. The AI enemy also has a biting sound when its touching the player (to indicate it is attacking the player). 
* Coded and readjusted the items, notably the daikon, the potion and the shield.
* Added more elements inside the scenes so the player can have more abilities to use and readjusted the game scene's setup. 

* We discussed many bugs and potential features, such as switching the key press for pickup to that of a mouseclick, but after further testing, it did not feel intuitive and thus we kept the keypress. Adjustments regarding the navmesh and the space bar feature was also discussed as the player requires the space bar button to climb the ramp leading to the second maze. 

## Design question to be answered by prototype
For this iteration, my main design questions revolve around the abilities and the audio feedback and is similar to the previous iterative design question as I implemented more features to allow such an experience (and I had previously not gotten the feedback I wanted).

Does the player feel more secure and resourceful with the increase in crate numbers (as well as the addition of a point light of top of them to make them easier to find inside the dark maze) and with the presence of sound feedback?

## List of questions for playtesters

* How is the balance between the background music's volume to that of the sound effects? (T)

* Is there any additional sound feedback you'd like to have? (T)

* Did you find any special items? If so, did you use them? What do you think of them? (T)

* Any additional feedback? (T)

### Post-Playtesting

## Notes from playtesting

* For most playtesters, the balance between the background music's volume to that of the sound effects was pretty good. There was a feedback regarding lowering the "low health" sound effect as well as that of the "pick up" sound. 

* Most playtesters did not find the need for additional sound feedback. However, one playtester did suggest to change the growling sound of the bunnies to fit the overall musical thematic better. Another playtester felt that the jump sound was confusing as the player does not actually jump (due to its navmesh component on it). Perhaps we can change the jump mechanism to one titled crawl. 

* All playtesters found items this time (in contrast to last playtests). The UI's information versus the objects abilities were indicative enough to show the players how to use them. The shield was a common favourite as it rewarded the player when used, whereas the daikon was the item that felt the least impactful. Each item serves to adjust the balance of the game. Playtesters did feel like it was a waste when they could not pick up more than one specific item at a time (but that was our intention). 

### Additional feedback
* For the most part, it seems that with this second iteration, we were able to fix many issues from previous playtests. We are very grateful for the positive feedback we have received.

## Reflection on result of playtest
After another weekly discussion with my teammate, we plan on delivering a final version with the final following changes:

* Tiffany: Adjustment tweaking of the volumes of the pickup sound effect as well as the low health warning sound effects. Adjust the daikon so that it is more noticeable, perhaps tweak its collider so that it actually stops the AI in its track properly. Adding an additional "frozen/eating daikon" sound feedback will be considered. 

* Wenyue: Adjustments to the minimap, animation speed, create a next button in order for returning players to skip the animation