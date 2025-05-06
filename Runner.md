### Game overview ###
Similar to a tnt run minigame, in this minigame the blocks the players step on are going to disappear after a little while. The players remaining at the end is going to be the winner.

---

Make sure to setup the corner locations correctly before saving the map. Also, Make sure to either set "break-all-blocks" as true, or add all the block options to the "blocks" list.
If for some reason you need to restore the map at some moment, you can use the command /runner (game-name) restoremap

**Default gamefile:**

```
enable-random: true
event-type: "runner"
display-name: "Runner"
display-icon: "golden_boots"
display-description: "The blocks that you step on will disappear.\n
You must avoid falling into the void and be the last\n
one surviving."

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
  - "The blocks that you step on"
  - "will disappear. You must avoid"
  - "falling into the void and be"
  - "the last one surviving."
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
scoreboard-tittle: "&b[Runner]"
                     
join-message: "[Runner] The blocks that you step on will disappear after a while. Try to be the last one surviving on the game"
starting-message: "§d[Runner] RUN!"

title-message: "Starting in"
starting-delay: 5
teleport-to-entrance: true
height: 0
break-all-blocks: false
blocks: ["GREEN_TERRACOTTA", "white_terracotta"]
play-music: false
music: "music_disc.blocks"
is-music-custom: false
use-countdown: true
