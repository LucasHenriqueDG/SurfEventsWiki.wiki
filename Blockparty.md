### Game overview ###
In this game, a random wool block is going to appear on the players inventory, and they must stando above this block to avoid falling and being eliminated. The last player standing will be the winner, or, if at the end of the round no players are left, there will be no winners.

The time for the players to try to find the sorted block will decrease as the game keeps running.

---
### Game File Description ###
- **Corner1**: fisrt corner location of the blocks (if schematics = false)
- **Corner2**: second corner location of the blocks (if schematics = false)
- **starting-time**: The starting time for the blocks to disappear after a random block be sorted.
- **safe-interval**: time between the blocks being restored until the next block to be sorted.
- **time-limit**: minimum time for the game (the time decreases from starting-time to this gradually).
- **use-schematics**: Use pre-made schematics instead of random patterns (worldedit required). If you set this option to true, make sure to use schematics that have the same size of the corner locations. Also, make sure that your schematics contains all the 16 wool colors.
- **schematics**: If use-schematics is true, you should put all the schematic names that you want to use on this list 
- **teleport-to-entrance**: Teleport or not the players to the entrance location (if false, you need to make sure the lobby location is within the game arena location)