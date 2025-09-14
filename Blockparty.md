### Game overview ###
In this game, a random wool block is going to appear on the players inventory, and they must stand above this block to avoid falling and being eliminated. The last player standing will be the winner, or, if at the end of the round no players are left, there will be no winners.

The time for the players to try to find the sorted block will decrease as the game keeps running.

---

Make sure to setup correctly both corner locations and adapt the other locations like lobby and entrance. The other values are optional.

---

If you want to use the schematics system, make sure to save the schematics that you are using at the lowest corner location of the schematic (with the lowest x and z values).

---

**Default gamefile:**

```
enable-random: true
display-name: "Block Party"
display-icon: "purple_wool"
display-description: "A random block will appear in your\n
inventory, you must try to stand above this block\n
before the times goes off."
starting-message: "Starting..."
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
  - "A random block will appear in your"
  - "inventory, you must try to stand"
  - "above this block"
  - "before the times goes off."
lobby:
  world: "world"
  x: 0.0
  y: 100.0
  z: 10.0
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
scoreboard-tittle: "&b[BlockParty]"

corner1:
  world: "world"
  x: 0.0
  y: 100.0
  z: 0.0
  
corner2:
  world: "world"
  x: 20.0
  y: 100.0
  z: 20.0

event-type: "blockparty"
join-message: "[BlockParty] A random wool block is going to appear in your inventory. You must try to stand above this block before the other blocks disappear."

teleport-to-entrance: false
starting-time: 6.0
safe-interval: 3.0
time-limit: 1.0
title-message: "Starting in"
starting-delay: 5

use-schematics: false
schematics: []
music: "music_disc.blocks"
play-music: false
is-music-custom: false
use-countdown: true



