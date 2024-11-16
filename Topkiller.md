### Game overview ###
This is a pvp minigame, where the players mus try to kill as many players as possible. The player with the most kills at the end of the time is going to be the winner. If there is a draw, all the players with the same amount of points will be teleported to the entrance location, and them the next one to kill another player is going to be the winner.

---
### Game File Description ###

- **time**: Time for the minigame to finish.

---

### Spawn locations setup ###
This game requires a special setup to work. After modifying the minigame file inside the games directory, you must use the following command to add the spawn locations:
- **/topkiller (event-name) setuplocations**

After that, you must go to the location that you want to add, and just type "add" on chat. You can add as many locations as you want to, but keep in mind that if there are more players than locations when the game begins, some players are going to be eliminated and will not be able to play.
When you are finished adding the spawn locations, just type "done" on chat, a json file is going to be created inside the "data" directory.