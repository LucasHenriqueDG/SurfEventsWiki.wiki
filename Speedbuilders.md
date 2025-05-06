### Game overview ###
A random build wil be shown for all the players, after that, they will have to try to replicate the build the most accurate way possible. At the end of each round, the player with the worst accuracy is going to be eliminated. The last player remaining is going to be the winner.

---

The amount of maximum allowed players is based on the amount of spawn locations that you add. If the game is duo mode, this amount is going to be the double of it.

Make sure to add as many buildings as you want. The buildings must be built in the "setup-center" location within the "radius" distance.

**Default gamefile:**

```
enable-random: true
event-type: "speedbuilders"
display-name: "SpeedBuilders"
display-icon: "bricks"
display-description: "A random building will appear in front of you.\n
You must memorize it, and try to reproduce it.\n"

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
  - "A random building will"
  - "appear in front of you."
  - "You must memorize it"
  - "and try to reproduce it."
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
scoreboard-tittle: "&b[SpeedBuilders]"


setup-center:
  world: "world"
  x: 0
  y: 100
  z: 0


join-message: "[Speedbuilders] Remember all the buildings that are going to be shown and try to replicate them. If your score is the lowest in the round, you will be eliminated."

duo-mode: false

starting-message: "&d[Speedbuilders] Building time!"
player-percentage-message: "[Speed Builders] You have made the building %percentage%% correct."
loser-message: "[Speed Builder] %player% had the worst building of this round with %percentage%%."
best-player-message: "[Speed Builders] %player% had the best building of this round with %percentage%%."
remaining-time-actionbar: "&aRemaining time: &f&l%time%"
checking-player-message: "[Speed Builders] Checking your build."
starting-round-message: "[Speed Builders] Be prepared for the next round..."
remember-build-message: "[Speed Builders] &a&lRemember this building."
build-time-finished-message: "[Speed Builders] &c&lTime is up! &r&cChecking the players buildings..."
not-enough-arenas-message: "[Speed Builders] &cThere is not enough arenas for you to play, try joining earlier next time."

time: 45
radius: 4
maximum-distance: 10
maximum-draws: 3
play-music: false
music: "music_disc.blocks"
is-music-custom: false