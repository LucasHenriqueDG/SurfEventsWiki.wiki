### Game overview ###
As the name says, this is a race where the players will be steering boats. When the players spawn, they will automatically be placed inside the boats and will not be able to leave them.

---

The amount of maximum players is defined by the amount of spawn locations you add for this game.

**Default gamefile:**

```
enable-random: true
event-type: "boatrace"
display-name: "Boat Race"
display-icon: "acacia_boat"
display-description: "Be the first one to cross the finish line\n
while steering your boat."


spectator-mode: true
announcements: 8
announcement-time: 30
minimum-players: 2
skip-to-starting-with: 6
starting-time-delay: 10
spectators-maximum-distance: 100

bossbar-message: "%delay% to start the game or %remaining_players% player(s)."
bossbar-ingame-message: "%delay% to finish the game."
bossbar-starting-message: "Game will start in %delay% seconds."
bossbar-color: "BLUE"
warmup-scoreboard:
  - "Be the first one to cross"
  - "the finish line while"
  - "steering your boat."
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
command-on-finish:
  -
global-commands-on-announce:
  -
global-commands-on-start:
  -
global-commands-on-finish:
  -
scoreboard-tittle: "&b[BoatRace]"

join-message: "[Boat Race] Be the first one to reach the finish line while steering your boat."
not-enough-boats-message: "[Boat Race] Unfortunately there are no boats available for you to participate. Try joining earlier next time."
title-message: "Starting in"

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

time: 90
play-music: false
music: "music_disc.stal"
is-music-custom: false