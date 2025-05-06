### Game overview ###

Based on the quake game, in this minigame the players will use their weapon to shoot on other players using right-click, they can also dash using left-click.
The player with the most points at the end of the time is going to be the winner.

---

The amount of maximum players allowed is determined by the amount of spawn locations.

**Default gamefile:**

```
enable-random: true
event-type: "quake"
display-name: "Quake"
display-icon: "stone_hoe"
display-description: "Use your gun to shoot in your enemies\n
and also to dash forward. The player with the highest score\n
by the end of the time will be the winner."
tie-break-message: "Next to score will be the winner"

spectator-mode: true
announcements: 8
announcement-time: 30
minimum-players: 2
skip-to-starting-with: 6
starting-time-delay: 10
spectators-maximum-distance: 100

bossbar-message: "%delay% to start the game or %remaining_players% player(s)."
bossbar-starting-message: "Game will start in %delay% seconds."
bossbar-ingame-message: "%delay% to finish the game."
bossbar-color: "BLUE"

warmup-scoreboard:
  - "Use your gun to shoot at"
  - "your enemies and also to"
  - "dash forward. The player with"
  - "the highest score by the end"
  - "of the time will be the winner."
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
scoreboard-tittle: "&b[Quake]"
                     

join-message: "[Quake] Use your gun to shoot at the other players. Use the right button of the mouse to dash forward."
starting-message: "&d[Quake] Shoot out!"
kill-message: "&a%killer% &f-> &c%killed%"
last-kill-message: "[Quake] &c&lThe next shooter to score a point is going to be the winner!"

shoot-max-distance: 45
weapon-item: "stone_hoe"
model-data: 0

jump-delay: 3.0
shoot-delay: 1.5
jump-intensity: 1.5

time: 20
tie-break-time: 30
play-music: false
music: "music_disc.pigstep"
is-music-custom: false