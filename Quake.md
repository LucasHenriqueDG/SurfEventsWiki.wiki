### Game overview ###

Based on the quake game, in this minigame the players will use their weapon to shoot on other players using right-click, they can also dash using left-click.
The player with the most points at the end of the time is going to be the winner.

---
### Game File Description ###
- **shoot-max-distance**: the maximum distance a player can be shoot.
- **weapon-item**: The item used to shoot/dash.
- **jump-delay**: delay for the player to dash again.
- **shoot-delay**: delay for the player to shoot again.
- **jump-intensity**: player dash speed.
- **time**: time for the game to finish.

---

 ### Spawn locations setup ###
This game requires a special setup to work. After modifying the minigame file inside the games directory, you must use the following command to add the spawn locations:
- **/quake (event-name) setuplocations**

After that, you must go to the location that you want to add, and just type "add" on chat. You can add as many locations as you want to, but keep in mind that if there are more players than locations when the game begins, some players are going to be eliminated and will not be able to play.
When you are finished adding the spawn locations, just type "done" on chat, a json file is going to be created inside the "data" directory.
