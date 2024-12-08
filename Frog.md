### Game overview ###
A random block is going to be selected to become a snow block until every block turns into snow, them, a red wool block is going to appear somewhere, the first player to reach that red wool block is going to be the winner.

The blocks that turn into snow will temporarily dissapear, and them the next time they will be back as a snow block. As the game advances, more and more blocks will turn into snow blocks, making the game more difficult, until there are no blocks left (all have turned into snow blocks). When that happens, the red wool block will appear on the place of some snow block.

---
### Game File Description ###
- **Corner1**: fisrt corner location of the blocks 
- **Corner2**: second corner location of the blocks
- **time**: time for the blocks to temporarily dissapear after one block type turns into snow block.
- **safe-interval**: time between the blocks appear and the next one turning into snow.
- **warmup-time**: time for the snow blocks to dissapear after the game begins.
- **red-wool-time**: time limit for the players to reach the red wool block when it appears.
- **teleport-to-entrance**: Teleport or not the players to the entrance location (if false, you need to make sure the lobby location is within the game arena location)

---

### Saving the arena ###
For the map to be saved, you must use the following command, **ONLY** after having set up the corner locations on the minigame file:
- **/frog (event-name) setuparena**

That will save the blocks inside the regions between the two corners. The only type of block that can't be used is the snow block.

A frog arena must look like something like this:
![Frog arena](https://i.imgur.com/2LGgEjK.png)