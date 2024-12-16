### Game overview ###
A random build wil be shown for all the players, after that, they will have to try to replicate the build the most accurate way possible. At the end of each round, the player with the worst accuracy is going to be eliminated. The last player remaining is going to be the winner.

---
### Game File Description ###
- **setup-center**: this location is used to save new buildings, and also to display the correct build at the end of each round.
- **time**: time for the players to build
- **radius**: distance from the center location for the players to be able to build (on the x/z axis).
- **duo-mode**: Should this event be duo mode? (In duo mode, players will have a duo player to share the same building spot, are they going to be helpful to each other?)

---

 ### Spawn locations setup ###
This game requires a special setup to work. After modifying the minigame file inside the games directory, you must use the following command to add the spawn locations:
- **/speedbuilders (event-name) setuplocations**

After that, you must go to the location the player is going to spawn **(make sure the distance is not greater than the radius + 5)**, and them, go to the center location corresponding to the building area for the player (see the example in the image bellow, the center location must be above the green terracota):

![image](https://i.imgur.com/PyS0QXB.png)

When you are finished, just type "done" on chat. Keep in mind that if there are more players than arenas when the game begins, the remaining players are going to be eliminated.

### Adding the builds ###
For the minigame to work, you must manually add the buildings that are going to be shown. For that, you are going to use the setup-center location and the radius as parameters to add new buildings.
You must build something in that region, and them, use the command:
- **/speedbuilders (event-name) savenew (build-name)**

replace (build-name) with any string you want.
You can check if the build was saved correctly by using the command:

- **/speedbuilders (event-name) check (build-name)**

Add as many builds as you can. 

If you want to remove a build, you can either remove its file inside the data directory, or using the command:
- **/speedbuilders (event-name) delete (build-name)**