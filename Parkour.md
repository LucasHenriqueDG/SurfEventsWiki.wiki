### Game overview ###
In this minigame, the players must compete to reach the sign before the others. You can use your own creativity to develop diverse parkour jumps and obstacles.

Example of sign:

![sign example](https://i.imgur.com/2HGYWqV.png)

---

You can place more than one sign, since the plugin will check for the sign text.

**Default gamefile:**

```
enable-random: true
event-type: "parkour"
display-name: "Parkour"
display-icon: "leather_boots"
display-description: "Be the first one to reach the sign\n
and complete the parkour."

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
bossbar-ingame-message: "%delay% to finish the game."
warmup-scoreboard:
  - "Be the first one to"
  - "reach the sign and"
  - "complete the parkour."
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
command-on-finish:
  -
global-commands-on-announce:
  -
global-commands-on-start:
  -
global-commands-on-finish:
  -
scoreboard-tittle: "&b[Parkour]"
                     
join-message: "[Parkour] Be the first to reach the sign to win this race."
starting-message: "§d[Parkour] RUN!"
update-checkpoint-message: "&aNew checkpoint saved!"
teleport-checkpoint-message: "&eTeleported to your previous checkpoint."
checkpoint-item-name: "&bCheckpoint"


sign-lines:
  - "[PARKOUR]"
  - "Click here"
  - "to finish"
  - "the event."

eliminate-water: false
restart-instead-of-eliminate: false
use-checkpoints: true
height: 0
time-limit: 300
play-music: false
music: "music_disc.blocks"
is-music-custom: false