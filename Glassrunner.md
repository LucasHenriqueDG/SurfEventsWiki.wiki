### Game overview ###
The players must run to the other side of the glass field before the time limit. The game finish if there is only one player left at the end of the round, or if the game reaches level 20.

Game arena example (you must ensure that the entrance is near the corner1)
![game arena](blob:https://imgur.com/8f71d382-b65b-4c99-9c73-40a7969650da)

---
### Game File Description ###
- **Corner1**: fisrt corner location of the blocks (if schematics = false)
- **Corner2**: second corner location of the blocks (if schematics = false)
- **difficulty**: this number is used to calculate the amount of blocks to remove in the next round, i using the default value of 13.5 (which means that 13.5% of the glass blocks are going to turn into air).
- **reuqire-level-20**: If true, the game only ends if the player reaches level 20, not allowing a player to be the winner at level 10 or 11 for example (event if he is the only one left).
- **wall-height**: The height of the wall that closes at the end of each round.
- **level-time**: Time for the players to reach the other side.