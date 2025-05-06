### Game overview ###
This is a pvp minigame, where the players mus try to kill as many players as possible. The player with the most kills at the end of the time is going to be the winner. If there is a draw, all the players with the same amount of points will be teleported to the entrance location, and them the next one to kill another player is going to be the winner.

---

The maximum amount of allowed players in this event will be based on the amount of spawn locations.

**Default gamefile:**
```
enable-random: true
event-type: "topkiller"
display-name: "TopKiller"
display-icon: "diamond_sword"
display-description: "Be the player with the highest\n
eliminations on the game to be the winner."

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
tie-break-message: "Next to score will be the winner"
warmup-scoreboard:
  - "Be the player with the highest"
  - "eliminations on the game to"
  - "be the winner."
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

entrance:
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
scoreboard-tittle: "&b[TopKiller]"
                     
join-message: "[Topkiller] Make points taking other players down. The player with the highest score is going to be the winner."
starting-message: "&d[TopKiller] Go!"
final-kill-message: "[TopKiller] &c&lThe next player to score a point is going to be the winner!"
kill-message: "[TopKiller] &a%killer% &f-> &c%killed%"

time: 90
tie-break-time: 30
play-music: false
music: "music_disc.pigstep"
is-music-custom: false