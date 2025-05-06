### Game overview ###
In this game, the players must use their bombs to eliminate the other players, the bombs can also break some specific blocks, and some perks can be found through the game, like extra bombs, extra power, shovel for moving bombs, etc.

The available perks are:
- extra bomb: The player can place more than one bomb per time
- extra power: Increases the range of the players bomb by 1
- shovel: the player can use the shovel to move bombs (even through barrier blocks)
- boots: the player can kick a bomb away.
- extra life: The player will receive an extra life, and after being damaged will be immune for 5 seconds.
- speed: the player gets speed 2 effect.
- blindness: THe player will get blindness effect for 7 seconds.
- landmine: The player will be able to place landimnes. The player will receive his landmine back when the last one he placed is activated. The landmines are cummulative, which means if the player finds another one, he will be able to place two landmines at the same time.

In the following image, the "wall-block" is the oak log, and the barrier blocks are the iron blocks:
![Bomberman arena](https://i.imgur.com/cgNogbE.png)

---

Make sure to setup correctly the corner locations.

**Default gamefile:**

```
enable-random: true
event-type: "bomberman"
display-name: "Bomberman"
display-icon: "tnt"
display-description: "Use your bombs to eliminate other players\n
and find perks to get stronger."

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
  - "Use your bombs to eliminate "
  - "other players"
  - "and find perks to get"
  - "stronger."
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
scoreboard-tittle: "&b[Bomberman]"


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

join-message: "[Bomberman] Place bombs to destroy blocks and eliminate other players. Do not bomb yourself!"
starting-message: "[Bomberman] Bomb it!"
extra-bomb-message: "[Bomberman] You got an extra bomb"
extra-landmine-message: "[Bomberman] You have found a landmine. If you find more you can place extra landmines."
extra-power-message: "[Bomberman] Now your bombs and mines are more powerful."
shovel-message: "[Bomberman] Now you can move bombs through blocks."
boots-message: "[Bomberman] Now you can kick bombs until they hit a block."
extra-life-message: "[Bomberman] You have found an extra life. If you lose one life, you gonna be invincible for 5 seconds."
speed-message: "[Bomberman] Gotta go fast."
blind-message: "[Bomberman] Someone have turned the lights off."
life-lost-message: "[Bomberman] You have lost one of your extra lives. You are invincible for 5 seconds..."

shovel-name: "&b&lMove Bombs"
boots-name: "&a&lKick Bomb"
landmine-name: "&9&lPlace Landmine"
bomb-name: "&4&lBomb"

title-message: "Starting in"
starting-delay: 5
blocks-percentage: 40
block: "cobblestone"
barrier-block: "iron_block"
bomb-time: 2.5
wall-block: "oak_log"
play-music: false
music: "music_disc.blocks"
is-music-custom: false
use-countdown: true
time: 300

