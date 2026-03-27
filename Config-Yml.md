```
messages:
  no-permission: "You don't have permission to do that."
  no-permission-join: "You don't have permission to join the event."
  already-started: "This event has already started! Try joining earlier next time."
  already-ingame: "You're already ingame. Use /event leave if you want to leave the event."
  no-event-running: "There's no event running currently."
  not-ingame: "You're not in an event to use this command."
  player-eliminated: "[Event] %player% got eliminated."
  spectating: "[Event] You're now spectating the event. You can leave by using /event leave."
  event-cancelled: "&d[Event] The event %event_name% was cancelled by the staff."
  starting-event: "[Event] Starting event..."
  not-enough-players: "[Event] The event %event_name% was cancelled due to insufficient players."
  winner: "[Event] %winner% won the event %event_name%!"
  no-winners: "[Event] No winners in the %event_name% event."
  time-limit: "[Event] The event %event_name% has reached its time limit with no winners."
  money-prize: "[Event] You have received &a%money% &fcoins for winning the event."
  disabled-command: "[Event] &cThis command is blocked during an event. To leave the event use &a/event leave&c."
  inventory: "[Event] &cYour inventory must be empty for you to join the event."
  invalid-argument: "You're using this command wrongly. Use /event to join an event and /event leave to leave an event."
  player-join: "&a&l+ &r&f%player%"
  player-leave: "&4&l- &r&f%player%"
  inventory-error: "&c[Event] Error trying to save/load your inventory. Report this error to an admin."
  inventory-login: "&b[Event] Your inventory was restored from the last event you've participated."
  player-inventory-error:  "&b[Surf Events] &cPlayer inventory contains items. Please inform this player to empty their inventory."
  player-not-found: "&b[Surf Events] &cPlayer not found."
  new-event-created: "&b[Surf Events] &fNew &d%event_type% &fevent created with name %event_name%&f. Now you need to edit the game file inside the &a&ogames&r &ffolder."
  next-event: "The next event is %event_name%, which will occur aat %time%"
  same-world-multiverse: "&cYou can't join an event while in this world."
  schedule-title: "Scheduled Events"
  schedule-previous: "Previous Page"
  schedule-next: "Next Page"
  event-full: "&cThis event is already full."
  spectator-warning: "&chey, you can not go too far away!"
  too-fast: "&cloading..."
  stats:
    - "&bShowing &6&b%player%&r &bdata:"
    - "&a&bTotal Wins:&r &f%wins%"
    - "&a&bTotal Plays:&r &f%total_plays%"
    - "&a&bWin Ratio:&r &f%win_rate%"
    - "&a&bMost Played Game:&r &f%most_played_game%"
    - "&a&bMost Played Type:&r &f%most_played_type%"
    - "&a&bGame with most wins:&r &f%most_wins_game%"
    - "&a&bType with most wins:&r &f%most_wins_type%"
  players-alive-scoreboard: "&3Remaining"

settings:
  allowed-commands: ["tell", "event"]
  use-scoreboards: true
  teleport-back: false
  use-minimessage: false
  save-inventories: true
  remove-exp: false
  inventory-login-delay: 3
  command-prizes-delay: 5
  enable-schedule-viewer: true
  update-gamefiles: true
  allow-join-when-full: false
  debug-messages: true
  use-custom-health: false
  health-value: 20.0
  clear-items-on-join: true
  event-list-display-filename: true
  schedule-enabled: true
  cache-stats: false
  custom-damage-listener: true
  clear-potion-effects: true
  warmup-scoreboard: true
  broadcast-worlds: []

locations:
  exit:
    world: "world"
    x: 0
    y: 80
    z: 0
    yaw: 90
    pitch: 0

schedule:
  - "event1,19:00"
  - "event2,12:00"


placeholders:
  no-game: "No Game running"
  monday: "Monday"
  tuesday: "Tuesday"
  wednesday: "Wednesday"
  thursday: "Thursday"
  friday: "Friday"
  saturday: "Saturday"
  sunday: "Sunday"
  random-name: "&bRandom"
  random-event-icon: "END_CRYSTAL"
  server-starter: "server"

finishing-phase:
  enabled: false
  time: 10
  entrance: "world,0,80,0"
  play-music: false
  is-custom-music: false
  music: "music_disc.blocks"
  trigger-fireworks: true
  firework-colors: ["red","green","blue"]
  firework-locations:
    - "world,0,100,0"
    - "world,10,100,10"
  global-commands-finishing-phase: []
  command-on-finishing-phase:
    - "msg %player% You are going to be teleported back soon."

log-system:
  enabled: true
  delete-after: 7
  editor-messages: false
  save-testing: false

discord-integration:
  enabled: false
  web-hook: "paste-the-url-here"
  send-starting-message: true
  starting-message: "%event% event is starting in our server."
  send-next-event-message: true
  next-event-message: "A %event% event is going to start in 5 minutes. Make sure to be online to participate!"
```