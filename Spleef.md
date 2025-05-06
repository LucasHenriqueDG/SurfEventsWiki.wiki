### Game overview ###
Players can break blocks using their hands, or, if enabled, by shooting arrows. If a player don't break any blocks, he will lose life points, to regenate life players must break blocks. You must avoid falling into the void. The last player remaining is going to be the winner

---


For the restoration to occur, you must previously save the map. On the In-Game editor, click on the save game map icon:
![icon](https://i.imgur.com/Pz2V5hp.png)

Make sure to first have set up the corner1 and corner2 locations correctly, since the map will be restored based on these locations.

**Default gamefile:**

```
enable-random: true
event-type: "spleef"
display-name: "Spleef"
display-icon: "stone_shovel"
display-description: "Break blocks to restore life and avoid falling\n
into the void.\n
The last player remaining will be the winner."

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
  - "Break blocks to restore life"
  - "and avoid falling into the void."
  - "The last player remaining"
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
scoreboard-tittle: "&b[Spleef]"
                     
join-message: "[Spleef] Destroy the blocks to regenerate your life and try to stand up."
starting-message: "§d[Spleef] Break it!"

title-message: "Starting in"
starting-delay: 5
teleport-to-entrance: true
height: 0
break-all-blocks: false
blocks: ["GREEN_TERRACOTTA"]
give-bow: true
play-music: false
music: "music_disc.cat"
is-music-custom: false
use-countdown: true

