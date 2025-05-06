### Game overview ###
In this minigame, there will be two teams, red and blue. The players will be sorted between these two teams, and them the game will start. The objective here is to capture the sheep and bring them to your base, which will make your team receive some points based on the sheep color. You can also steal sheep from the enemy's base, and must keep your sheep in yours. The team with the highest score by the end of the game will be the winner.

---

The recommended number of sheep spawn locations can vary depending on the size of your map, but the most appropriate for most cases would be 2.

The sheep will be considered captured when they are close enough to your team spawn location.

**Default gamefile:**

```
enable-random: true
event-type: "sheepwars"
display-name: "SheepWars"
display-icon: "WHITE_WOOL"
display-description: "Capture sheep to score points."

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
  - "Capture sheep to score points."
  - "Some sheep gives your team"
  - "more points. You can"
  - "steal sheep from your"
  - "enemies base."
enable-team-selection: true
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
scoreboard-tittle: "&b[SheepWars]"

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

join-message: "[SheepWars] Capture sheep to make points. The team with the highest score at the end of the time will be the winner."
starting-message: "&d[SheepWars] Capture time!"
team-full-message: "[SheepWars] This team is already full."
team-selected-message: "[SheepWars] You have selected your team!"
already-in-this-team: "[SheepWars] you are already in this team!"
team1-name: "RED"
team2-name: "BLUE"
eliminated-to-balance-message: "&cYou were eliminated to balance the teams."
tie-break-message: "30 extra seconds for the game to end..."


time: 120
invincible-time: 3
kick-if-uneven: false
play-music: false
music: "music_disc.pigstep"
is-music-custom: false
sheep-spawn-delay: 20
blue-points: 1
green-points: 2
red-points: 3
purple-points: 5
slowness-on-capture: false