### Game overview ###
In this minigame, there will be two teams, red and blue. The players will be sorted between these two teams, and them a paintball game will start. Using the weapon item, the players can launch snowballs to hit other players and make points. The team with more points at the end of the time will be the winner.

---

**Default gamefile:**

```
enable-random: true
event-type: "paintball"
display-name: "Paintball"
display-icon: "snowball"
display-description: "Use your gun to shoot snowball\n
in your enemies. The team with the highest score will\n
be the winner."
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
  - "Use your gun to shoot snowball
  - in your enemies."
  - "The team with the highest"
  - "score will be the winner."
enable-team-selection: true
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
scoreboard-tittle: "&b[Paintball]"

entrance1:
  world: "world"
  x: 0
  y: 100
  z: 0
  yaw: 90
  pitch: 0

entrance2:
  world: "world"
  x: 20
  y: 100
  z: 0
  yaw: 180
  pitch: 0

join-message: "[Paintball] Shoot snowballs using your gun to defeat your enemies The team with the highest score win."
starting-message: "&d[Paintball] Shoot out!"
last-kill-message: "[Paintball] &c&lThe next team to score a point is going to be the winner!"
team-full-message: "[Paintball] This team is already full."
team-selected-message: "[Paintball] You have selected your team!"
already-in-this-team: "[Paintball] you are already in this team!"
kill-message: "&a%shooter% &fx &c%target%"
team1-name: "RED"
team2-name: "BLUE"
weapon: "iron_hoe"
eliminated-to-balance-message: "&cYou were eliminated to balance the teams."
weapon-name: "&8&lSnowball Launcher"
model-data: 0

time: 90
tie-break-time: 30
invincible-time: 3
kick-if-uneven: false
play-music: false
music: "music_disc.pigstep"
is-music-custom: false
weapon-cooldown: 10