***
Welcome to the Cart315-Prototype1 Round 2 (team) wiki!

# Design journal for team iterative 1 - 08/04/2020
### Pre-Playtesting 

## Thought process on how the previous playtest for team prototype 3 impacted this first iterative.

From prototype 3, Wenyue and I merged the following components into it:

### From each of our individual prototypes

* From my individual prototype: AI enemy character that is looking for a destination. However, instead of looking for the win, it chases the player. 

* From Wenyue's individual prototype: Escape room that has become an inverted maze escape (instead of escaping the maze, player has to find the inner escape inside the maze - which is shown as a treasure chest). 

### From Team Prototype 3
* We previously added a mini-map to help the player navigate the maze and track the distance from the AI enemy to them, as well as a daikon that would slow down the enemy AI. 

* Our initial aim was to create a beautiful yet stressful inverted escape maze game. I focused on addressing the balance between the enemy AI and the player last prototype to this first iterative. 

## Design question to be answered by prototype

My design question this week is regarding the added changes to the player, the AI enemy, the assets and audio feedback.

Does the player feel more resourceful now that we have added more feedback and resources for them? How does this affect the stress and tension they feel?


## List of questions for playtesters

* Which items did you discover? Which ones did you like?

* Would you like to see more AI enemy, with different behaviours?
* How do you feel regarding the player speed and movement?
* What did you think of the audio feedback? Is there any other audio feedback you'd like to see.

### Post-Playtesting

## Notes from playtesting

* Most playtesters did not understand how to break the crates nor did they find many as there were very limited numbers. Those who did find items ended up not using them as they did not feel the need.  

* Playtesters felt that more potential behaviours for different AI monsters would be a nice addition. Though the current AI enemy is spooky, it does not feel as interesting due to the lack of animation and change in behaviour.

* Most player controls were fine, but playtesters did raise concern regarding the camera turning speed, the speed of the player as well as the shift feature that was "hidden". One playtester did find the speed of the player good enough to make them anxious.

* Many playtesters wanted to hear an AI attacking the player audio feedback as well as some AI monster cries that could be heard from time to time (especially when the AI was near). A suggestion for an eerie and cute background music to help with the atmosphere. Another audio feedback was a low player health warning that goes along with the red health bar indicator. This would be able to create a sense of urgency.

* Overall, playtesters did not feel very resourceful due to not finding items/not feeling threatened by the enemies and there remains a lot of tweaking on balance of the number of items versus the damages cause by the AI monsters. 

* Playtesters did like the dark, eerie yet cute atmosphere that the game visuals created. 

## Reflection on result of playtest
After a call with my teammate to discuss the feedback, here are the changes we'd like to implement:

* Populate the maze - Add more crates with more AI monsters as well as more items. However, limit the possession of each type of item (daikon, potion) to only one at a time inside the player's inventory. This will prevent the hoarding of resources and keep the balance and tension of the game. 

* Increase the difficulty of the AI as well as the number of AI enemies to allow players to use the items they found. 

* Adjust the player controls by disabling the shift, either removing or readjusting the jump so that the height is apparent. The camera's turning speed will be slowed.

* Sound effects will be added to the AI monsters.

* A background track will be produced and looping throughout the entire game. 

* An inventory with icons will be coded to showcase what the player has in their possession and will indicate when they used something. 

* If time permits, the feature of an extra item (the shield) will be added to the game. For now, we want to focus on making sure the first two items are working properly. 

#### Smaller fixes

*Adjust the UI so that the player understands that pressing F also breaks the box. An alternative test will be tried to change the pickup to a mouse click instead so that it is more intuitive and direct. 

*Re-adjust the pickup colliders so that pick up is smoother. 

* Fix the different bugs regarding the use of the daikon and the clipping of the player near the edge of the crevice that leads to the second maze. 

* For future consideration, there might be new AI behaviour to add gameplay interest. 


