### Game overview ###
In this game, a random player will be selected to hold an potato, they must pass the potato to another player to avoid keep it when the timer reaches zero.

The last player remaining will be the winner.

---

**Default gamefile:**

```
enable-random: true
display-name: "Hot Potato"
display-icon: "POTATO"
display-description: "Avoid holding the potato when the time hits zero."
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
bossbar-ingame-message: "%delay% to explode the potato."
current-holder-message: "&a %player% is holding the potato"
holding-message: "&c&lYou are holding the potato"
starting-message: "Avoid the potato!"

warmup-scoreboard:
  - "Avoid holding the potato"
  - "when the time hits zero."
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
command-on-finish:
  -
global-commands-on-announce:
  -
global-commands-on-start:
  -
global-commands-on-finish:
  -
scoreboard-tittle: "&b[HotPotato]"

event-type: "hotpotato"
join-message: "[HotPotato] Avoid holding the potato when the time hits zero.."

teleport-to-entrance: true
explosion-delay: 20
title-message: "Starting in"
starting-delay: 5
glowing-duration: 10
glow-effect: true

music: "music_disc.blocks"
play-music: false
is-music-custom: false
use-countdown: true