### Game overview ###
This is basicaly a pvp tournament.
The players will be selected to fight between each other, until only one player last.

---

You can change the "free-for-all" option to choose between a round based event or a free-for-all. If you choose the free-for-all mode, make sure to set the entrance location inside the arena. If you choose the round based system, the entrance location must be outside the pvp area, since this locations is the one the players are going to be teleported after the end of the match if they win.

**Default game file:**

```
enable-random: true
event-type: "fight"
display-name: "Fight"
display-icon: "stone_sword"
display-description: "A PvP tournament where the last players\n
remaining will be the winner."

spectator-mode: true
announcements: 8
announcement-time: 30
minimum-players: 2
skip-to-starting-with: 6
starting-time-delay: 10
spectators-maximum-distance: 100
free-for-all: false
free-for-all-delay: 15

bossbar-message: "%delay% to start the game or %remaining_players% player(s)."
bossbar-starting-message: "Game will start in %delay% seconds."
bossbar-color: "BLUE"
bossbar-ingame-message: "%delay% to finish the duel."
warmup-scoreboard:
  - "A PvP tournament where the"
  - "last players remaining"
  - "will be the winner."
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
scoreboard-tittle: "&b[Fight]"
                     
join-message: "[Fight] Defeat the other players and become the champion!"
duo-damage-message: "[Fight] You can not damage your ally!"

duo-mode: false

entrance1:
  world: "world"
  x: 0
  y: 100
  z: 0
  yaw: 90
  pitch: 0

entrance2:
  world: "world"
  x: 0
  y: 100
  z: 0
  yaw: 90
  pitch: 0

time: 30
starting-message: "&d[Fight] Starting Event"
next-round-message: "&a%player1% &fx &c%player2%"
round-winner-message: "%winner% won the duel."
play-music: false
music: "music_disc.pigstep"
is-music-custom: false