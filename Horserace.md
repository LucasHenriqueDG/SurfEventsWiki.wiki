### Game overview ###
As the name says, this is a race where the players will be mounting horses. When the players spawn, they will automaticaly mount the horses and will not be able to dismount them.

---

The amount of maximum players is defined by the amount of spawn locations you add for this game.

**Default gamefile:**

```
enable-random: true
event-type: "horserace"
display-name: "Horse Race"
display-icon: "saddle"
display-description: "Be the first one to cross the finish line\n
while mounting your horse."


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
  - "riding your horse."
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
scoreboard-tittle: "&b[HorseRace]"
                     
join-message: "[Horse Race] Be the first one to reach the finish line while riding your horse."
not-enough-horses-message: "[Horse Race] Unfortunately there are no horses available for you to participate. Try joining earlier next time."
title-message: "Starting in"
starting-delay: 5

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
height: 0
play-music: false
music: "music_disc.stal"
is-music-custom: false
