### Game overview ###
A random block is going to be selected to become a snow block until every block turns into snow, them, a red wool block is going to appear somewhere, the first player to reach that red wool block is going to be the winner.

The blocks that turn into snow will temporarily dissapear, and them the next time they will be back as a snow block. As the game advances, more and more blocks will turn into snow blocks, making the game more difficult, until there are no blocks left (all have turned into snow blocks). When that happens, the red wool block will appear on the place of some snow block.

---

A frog arena must look like something like this:
![Frog arena](https://i.imgur.com/2LGgEjK.png)

---

Make sure to setup correctly the corner locations before saving the map.


**Default gamefile:**
```
enable-random: true
event-type: "frog"
display-name: "Frog"
display-icon: "red_wool"
display-description: "Jump from one block to another avoiding\n
standing above snow blocks. Be the first one to reach the\n
red wool block when it appears."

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
bossbar-ingame-message: "%delay% for the snow blocks to disappear."
warmup-scoreboard:
  - "Jump from one block to another"
  - "avoiding standing above snow blocks."
  - "Be the first one to reach the"
  - "red wool block when it appears."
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
scoreboard-tittle: "&b[Frog]"
                     

corner1:
  world: "world"
  x: 0
  y: 100
  z: 0
corner2:
  world: "world"
  x: 20
  y: 100
  z: 20

join-message: "[Frog] Avoid standing on the snow blocks. Wait for the red wool block to appear to win the game."
red-wool-message: "[Frog] The red wool block has appeared! Reach it to win the game."
warmup-message: "[Frog] The snow blocks are going to disappear in %time% seconds."

teleport-to-entrance: true
time: 10
safe-interval: 5
warmup-time: 15
red-wool-time: 30
play-music: false
music: "music_disc.blocks"
is-music-custom: false