### Game overview ###
In this minigame, there will be two teams, red and blue. The players will be sorted between these two teams, and them the game will start. The objective here is to capture all the enemies to your base, which will make your team receive one point. You can also save your allies if they are captured by right clicking on them when they are inside the prison (other team base) and bring them to your base.

---

Example image of a team base:
![base](https://i.imgur.com/9CMujok.png)

The player will mount you when you are capturing them:
![capturing](https://i.imgur.com/xT3pEN8.png)


---

Make sure to setup the entrance locations above a red wool and a blue wool for each team, since those are going to be used to check if the player is in prison.

**Default gamefile:**

```
enable-random: true
event-type: "capture"
display-name: "Capture"
display-icon: "blue_wool"
display-description: "Defeat your enemies and bring them\n
to your base to capture them. The team which capture all the\n
players from the enemies team will get a point. The \n
first team to make three point will be the winner."

spectator-mode: true
announcements: 8
announcement-time: 30
minimum-players: 2
skip-to-starting-with: 6
starting-time-delay: 10
spectators-maximum-distance: 100

bossbar-message: "%delay% to start the game or %remaining_players% player(s)."
bossbar-starting-message: "Game will start in %delay% seconds."
bossbar-ingame-message: "%delay% to finish the game."
bossbar-color: "BLUE"
warmup-scoreboard:
  - "Defeat your enemies and bring them"
  - "to your base to capture them."
  - "The team which capture all the"
  - "players from the enemies team"
  - "will get a point."
  - "The first team to make three"
  - "points will be the winner."
lobby:
  world: "world"
  x: 0
  y: 100
  z: 0
  yaw: 90
  pitch: 0

spectators:
  world: "world"
  x: 0
  y: 100
  z: 0
  yaw: 90
  pitch: 0

announce-message:
  - "&d[Event] %surfevents_current_game% is going to start soon."
  - "&d[Event] To join, use /event."
  - "&d[Event] Reward: 5000 coins."
  - "&d[Event] This event has PvP &4OFF&d."

money-prize: 100.0
command-prizes:
  - say %player% won the event!
command-on-join:
  - msg %player% You have joined the event, good luck!
command-on-leave:
  -
global-commands-on-announce:
  -
global-commands-on-start:
  -
global-commands-on-finish:
  -
scoreboard-tittle: "&b[Capture]"

entrance1:
  world: "world"
  x: 0
  y: 100
  z: 0
  yaw: 90
  pitch: 0

entrance2:
  world: "world"
  x: 20
  y: 100
  z: 0
  yaw: 180
  pitch: 0

join-message: "[Capture] Capture all the enemies to score a point. The team that makes 3 points first will be the winner."
starting-message: "&d[Capture] Capture!"
team-full-message: "[Capture] This team is already full."
team-selected-message: "[Capture] You have selected your team!"
already-in-this-team: "[Capture] you are already in this team!"
cancel-capture-message: "You are not being captured anymore."
cant-leave-prison-message: "You can't leave the prison while captured."
capturing-message: "%capturer% is capturing %captured%."
captured-message: "%capturer% captured %captured%."
saving-message: "%player% is saving you."
saved-message: "%saver% saved %player%"
actionbar-message: "%time% seconds to free you."
team-won-round-message: "%team_name% won this round!."
team1-name: "RED"
team2-name: "BLUE"
team1-spawn-block: "red_wool"
team2-spawn-block: "blue_wool"
eliminated-to-balance-message: "&cYou were eliminated to balance the teams."
enable-team-selection: true


score-to-win: 3
capturing-time: 60
time: 600
kick-if-uneven: false
play-music: false
music: "music_disc.pigstep"
is-music-custom: false