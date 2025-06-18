### Game overview ###
A classic skywars minigame. You can set regular and center chests, with different loots, the loots are going to be randomized.

---

The chests are going to be determined based on the "radius" and "center-chest-distance" distances from the "entrance" location.

The maximum amount of allowed players is based on the amount of spawn locations. If the game is duo-mode, this amount will be the double of it.

Make sure to add the items with the correct amount, since each slot is going to be saved the exact way they are in your inventory, just like the example below:

![loot example](https://i.imgur.com/rESqdG7.png)

Also, make sure to setup correctly the corner locations before saving the map.

**Default gamefile:**

```
enable-random: true
event-type: "skywars"
display-name: "Skywars"
display-icon: "bow"
display-description: "You must defeat all the other players\n
from the other islands. Get the best weapons on the chest loots\n
and survive. The chests on the center have better items."

spectator-mode: true
announcements: 8
announcement-time: 30
minimum-players: 2
skip-to-starting-with: 6
starting-time-delay: 10
spectators-maximum-distance: 100

bossbar-ingame-message: "%delay% to finish the game."

bossbar-message: "%delay% to start the game or %remaining_players% player(s)."
bossbar-starting-message: "Game will start in %delay% seconds."
bossbar-color: "BLUE"
warmup-scoreboard:
  - "You must defeat all the"
  - "other players from the"
  - "other islands. Get the best"
  - "weapons on the chest loots"
  - "and survive. The chests on"
  - "the center have better items."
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

deathmatch-spawn:
  world: "world"
  x: 10.0
  y: 100.0
  z: 10.0
  yaw: 90.0
  pitch: 0.0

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
scoreboard-tittle: "&b[Skywars]"
                     
join-message: "[Skywars] Colect items from the chests and defeat all the other players."
duo-damage-message: "[Skywars] You can not damage your ally!"
player-death-message: "%player% was slain by %damager%"
player-death-message-nokiller: "%player% died."


duo-mode: false

corner1:
  world: "world"
  x: 0
  y: 100
  z: 0
corner2:
  world: "world"
  x: 2
  y: 102
  z: 2

starting-message: "&d[Skywars] Time to battle!"
not-enough-arenas-message: "[Skywars] &cThere is not enough arenas for you to play, try joining earlier next time."
outside-arena-message: "[Skywars] You are trying to build outside the arena limit."
radius: 50
center-chests-distance: 10
time: 300
play-music: false
music: "music_disc.pigstep"
is-music-custom: false
drop-items: true
generate-on-break: false
deathmatch-delay: 120
deathmatch-message: "&c[SkyWars] &4Starting death-match phase in 10 seconds..."
deathmatch: false
