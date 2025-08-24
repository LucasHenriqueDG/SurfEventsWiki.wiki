### Game overview ###
A traditional Bedwars minigame. Here the objective is to destroy the bed of all the other teams, so them you can eliminate your opponents. You can collect ores to trade items and upgrades with the seller npc.

You can check each value description through the In-Game editor.

---

For the event to work, you must ensure that the forge locations, diamond spawn locations, emerald spawn locations and corner locations are all on the same world.

The plugin will detect automatically the nearest bed when it is broken for each team. You must ensure that you follow the correct order for the forge locations when you set up them (the correct order is described in the In-Game editor).

If the game reaches its time limit, all the players are going to be teleported to the "deathmatch-spawn" location, and all the beds are going to be considered as broken.

For a good minigame experience, some recommended values are:
- 2 emerald spawn locations;
- 4 diamond spawn locations;
- 900 seconds of game time;

The forge locations amount must be 4 (but you can add more than 1 per team if you want).

**Default gamefile:**

```
enable-random: true
display-name: "Bedwars"
display-icon: "RED_BED"
display-description: "Destroy the bed of every team and then kill your enemies."
starting-message: "Starting..."
spectator-mode: true
announcements: 8
announcement-time: 30
minimum-players: 2
skip-to-starting-with: 6
starting-time-delay: 10
spectators-maximum-distance: 100
time: 900
bossbar-message: "%delay% to start the game or %remaining_players% player(s)."
bossbar-starting-message: "Game will start in %delay% seconds."
bossbar-color: "BLUE"
bossbar-ingame-message: "%delay% to finish the game."

warmup-scoreboard:
  - "Destroy the bed of every team"
  -  "and then kill your enemies."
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
entrance3:
  world: "world"
  x: 0
  y: 100
  z: 0
  yaw: 90
  pitch: 0
entrance4:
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
scoreboard-tittle: "&b[BedWars]"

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

deathmatch-spawn:
  world: "world"
  x: 10.0
  y: 100.0
  z: 10.0
  yaw: 90.0
  pitch: 0.0

event-type: "bedwars"
join-message: "&c[BedWars] &aDestroy the bed of every team and then kill your enemies."
kill-message: "&c[BedWars] &a%killer% &f-> &c%killed%"
team-eliminated-message: "&c[&cBedWars] &f%team% &cwas eliminated."
winner-team-message: "&c[BedWars] &5%team% &fis the winner."
team-bed-broken-message: "&c[BedWars] &f%player% &abroke the &f%team% &ateam bed."
team-bed-destroyed-message: "&c[BedWars] &f%team% &cteam bed was destroyed."
building-outside-message: "&c[BedWars] You can't build outside the limits of the arena."
forge-upgrade-message: "&c[BedWars] &f%player% &aupgraded the forge level!"
protection-upgrade-message: "&c[BedWars] &f%player% &aupgraded the protection level!"
attack-upgrade-message: "&c[BedWars] &f%player% &aupgraded the attack level!"
efficiency-upgrade-message: "&c[BedWars] &f%player% &aupgraded the efficiency level!"
deathmatch-message: "&c[BedWars] &4Starting death-match phase in 10 seconds..."
respawning-message: "&c[BedWars] &fRespawning in 5 seconds..."
team-full-message: "&c[BedWars] This team is already full."
team-selected-message: "&c[BedWars] You have selected your team!"
already-in-this-team: "&c[BedWars] you are already in this team!"
music: "music_disc.blocks"
play-music: false
is-music-custom: false
drop-ores: false
limit-players: false
enable-team-selection: true


red-team: "&cred"
blue-team: "&9blue"
green-team: "&agreen"
yellow-team: "&eyellow"
red-team-scoreboard: "&cred"
blue-team-scoreboard: "&9blue"
green-team-scoreboard: "&agreen"
yellow-team-scoreboard: "&eyellow"
forge-upgrade-name: "Upgrade team forge"
protection-upgrade-name: "Upgrade team defense"
sharpness-upgrade-name: "Upgrade team attack"
efficiency-upgrade-name: "Upgrade team efficiency"
iron-name: "iron"
gold-name: "gold"
diamond-name: "diamond"
emerald-name: "emerald"
blocks-name: "Blocks"
weapons-name: "Weapons"
utils-name: "Utils"
upgrades-name: "Upgrades"
tools-name: "Tools"
foods-name: "Food"


forge-locations: []
diamond-locations: []
emerald-locations: []
npc-locations: []
spawn-protection: 5
maximum-players: 16
respawn-delay: 5
deathmatch-delay: 120