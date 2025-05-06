### Game overview ###
Two players will be sorted to battle against each other, trying to punch the enemy into the void.
**Damage is disabled** in this event, the objective is to use the knockback to punch your enemy to the void.

---

You can change the "free-for-all" option to choose between a round based event or a free-for-all. If you choose the free-for-all mode, make sure to set the entrance location inside the arena. If you choose the round based system, the entrance location must be outside the pvp area, since this locations is the one the players are going to be teleported after the end of the match if they win.

Make sure to setup a proper value for the "height", since this is going to determine if a player was eliminated or not.

**Default gamefile:**
```
enable-random: true
event-type: "sumo"
display-name: "Sumo"
display-icon: "stick"
display-description: "Punch your enemy away from the arena.\n"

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
bossbar-ingame-message: "%delay% to finish the duel."
warmup-scoreboard:
  - "Punch your enemy away from the arena."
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
scoreboard-tittle: "&b[Sumo]"
                     
join-message: "[Sumo] Punch your enemy to outside the arena!"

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

height: 0
time: 30
starting-message: "&d[Sumo] Starting Event!"
next-round-message: "&a%player1% &fx &c%player2%"
round-winner-message: "%winner% won the duel."
play-music: false
free-for-all: false
music: "music_disc.pigstep"
is-music-custom: false