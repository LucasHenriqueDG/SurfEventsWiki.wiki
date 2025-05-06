### Game overview ###
The players must run to the other side of the glass field before the time limit. The game finish if there is only one player left at the end of the round, or if the game reaches level 20.

Game arena example (you must ensure that the entrance is near the corner1)
![game arena](https://i.imgur.com/0WGFrIh.png)

---

The "difficulty" value is the percentage of blocks that are going to be turned to air blocks the next round, the default value is the recommended value for a better game experience.

**Default gamefile:**
```
enable-random: true
event-type: "glassrunner"
display-name: "GlassRunner"
display-icon: "glass"
display-description: "Run from one side to another without\n
falling in the holes."

spectator-mode: true
announcements: 8
announcement-time: 30
minimum-players: 2
skip-to-starting-with: 6
starting-time-delay: 10
spectators-maximum-distance: 100

bossbar-message: "%delay% to start the game or %remaining_players% player(s)."
bossbar-starting-message: "Game will start in %delay% seconds."
bossbar-color: "BLUE"
warmup-scoreboard:
  - "Run from one side to another"
  - "without falling in the holes."
lobby:
  world: "world"
  x: 0
  y: 100
  z: 0
  yaw: 90
  pitch: 0

entrance:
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
scoreboard-tittle: "&b[Glass Runner]"
                     
corner1:
  world: "world"
  x: 0
  y: 100
  z: 0
corner2:
  world: "world"
  x: 40
  y: 100
  z: 20


join-message: "[Glass Runner] Run to the other side avoiding falling into the void. Be the last one or reach level 20 to win."
level-message: "&d[Glass Runner] Level %level%."
interval-message: "&d[Glass Runner] Starting next level in 5 seconds..."
action-bar: "&aRemaining time: %time% seconds."

teleport-to-entrance: true
difficulty: 13.5
require-level-20: false
wall-height: 3
level-time: 16
play-music: false
music: "music_disc.wait"
is-music-custom: false
