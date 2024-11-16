### Game overview ###
As the name says, this is a race where the players will be mounting horses. When the players spawn, they will automaticaly mount the horses and will not be able to dismount them.

---
### Game File Description ###
- **corner1**: first corner of the finish line region the players must reach to win
- **corner2**: second corner of the finish line region the players must reach to win
- **time**: Time to finish the event if no players reach the final region.
- **height**: if players are bellow that height, they will be eliminated.

---

 ### Spawn locations setup ###
This game requires a special setup to work. After modifying the minigame file inside the games directory, you must use the following command to add the spawn locations:
- **/horserace (event-name) setuplocations**

After that, you must go to the location that you want to add, and just type "add" on chat. You can add as many locations as you want to, but keep in mind that if there are more players than locations when the game begins, some players are going to be eliminated and will not be able to play.
When you are finished adding the spawn locations, just type "done" on chat, a json file is going to be created inside the "data" directory.
