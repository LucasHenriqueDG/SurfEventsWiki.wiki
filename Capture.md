### Game overview ###
In this minigame, there will be two teams, red and blue. The players will be sorted between these two teams, and them the game will start. The objective here is to capture all the enemies to your base, which will make your team receive one point. You can also save your allies if they are captured by right clicking on them when they are inside the prison (other team base) and bring them to your base.

---
### Game File Description ###
- **entrance1**: spawn location of the first team
- **entrance2**: spawn location of the second team
- **team1-spawn-block**: the block that will be the floor of the team base for team1 (red). Make sure to place at least a 3x3 area or bigger, since this will check if the player is in prison or not.
- **team2-spawn-block**: the block that will be the floor of the team base for team2 (blue). Make sure to place at least a 3x3 area or bigger, since this will check if the player is in prison or not.
- **enable-team-selection**: should players be able to select their teams before the game?
- **score-to-win**: How much points a team will need to make to win
- **capturing-time**: maximum time a player can hold another one. When the time is reached, the player being carried will be free again.

---
### Setting up the kit ###
To setup the items that the players are going to receive during the pvp, you must take them within your inventory, and them use the command:
- **/capture (event-name) setupkit**

Example image of a team base:
![base](https://i.imgur.com/9CMujok.png)

The player will mount you when you are capturing them:
![capturing](https://i.imgur.com/xT3pEN8.png)