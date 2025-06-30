### Game overview ###
In this event, there will be two teams, and both must try to attack the enemy's totem, causing damage using their axes. Players will be allowed to build, so try creating a game kit with a couple of building blocks (they won't be allowed to destroy the original blocks from the arena). The first team to destroy the enemy's totem is going to be the winner.

---


**Default gamefile:**
```
enable-random: true
display-name: "Tribal"
display-icon: "WOODEN_AXE"
display-description: "Destroy the totem of other team to achieve victory."
starting-message: "Starting..."
spectator-mode: true
announcements: 8
announcement-time: 30
minimum-players: 2
skip-to-starting-with: 6
starting-time-delay: 10
spectators-maximum-distance: 100
time: 300
bossbar-message: "%delay% to start the game or %remaining_players% player(s)."
bossbar-starting-message: "Game will start in %delay% seconds."
bossbar-color: "BLUE"
bossbar-ingame-message: "%delay% to finish the game."

warmup-scoreboard:
  - "Destroy the other team's totem"
  - "to achieve victory"
lobby:
  world: "world"
  x: 0.0
  y: 100.0
  z: 10.0
  yaw: 90
  pitch: 0

entrance1:
  world: "world"
  x: 0
  y: 100
  z: 0
  yaw: 90
  pitch: 0
entrance2:
  world: "world"
  x: 0
  y: 100
  z: 0
  yaw: 90
  pitch: 0
totem1:
  world: "world"
  x: 0
  y: 100
  z: 0
  yaw: 90
  pitch: 0
totem2:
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
scoreboard-tittle: "&b[Tribal]"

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

event-type: "tribal"
join-message: "&c[Tribal] &aDestroy the totem of other team to achieve victory."
kill-message: "&c[Tribal] &a%killer% &f-> &c%killed%"
team-eliminated-message: "&c[&cTribal] &f%team% &cwas eliminated."
winner-team-message: "&c[Tribal] &5%team% &fis the winner."
building-outside-message: "&c[Tribal] You can't build outside the limits of the arena."
respawning-message: "&c[Tribal] &fRespawning in 5 seconds..."
team-full-message: "[Tribal] This team is already full."
team-selected-message: "[Tribal] You have selected your team!"
already-in-this-team: "[Tribal] you are already in this team!"
building-too-close-message: "&c[Tribal] You are not allowed to build here."
red-team: "RED"
blue-team: "BLUE"
totem-blocks:
  - "ANVIL"
  - "OAK_WOOK"
  - "OAK_WOOD"
  - "OBSERVER"
totems-yaw: 90.0
music: "music_disc.blocks"
play-music: false
is-music-custom: false
drop-ores: false
limit-players: false
enable-team-selection: true
only-axes: true
spinning-totem: true

red-team-scoreboard: "red"
blue-team-scoreboard: "blue"

spawn-protection: 5
maximum-players: 16
respawn-delay: 5
damage-threshold: 5
totem-health: 500
