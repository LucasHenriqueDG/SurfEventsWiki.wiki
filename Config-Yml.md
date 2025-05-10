```# Global Messages
no-permission-message: "You don't have permission to do that."
no-permission-message-join: "You don't have permission to join the event."
already-started-message: "This event has already started! Try joining earlier next time."
already-ingame-message: "You're already ingame. Use /event leave if you want to leave the event."
no-event-running-message: "There's no event running currently."
not-ingame-message: "You're not in an event to use this command."
player-eliminated-message: "[Event] %player% got eliminated."
spectating-message: "[Event] You're now spectating the event. You can leave by using /event leave."
event-cancelled-message: "&d[Event] The event was cancelled by the staff."
starting-event: "[Event] Starting event..."
not-enough-players-message: "[Event] The event was cancelled due to insufficient players."
winner-message: "[Event] %winner% is the winner!"
no-winners-message: "[Event] No winners in the event."
time-limit-message: "[Event] The event has reached its time limit with no winners."
money-prize-message: "[Event] You have received &a%money% &fcoins for winning the event."
disabled-command: "[Event] &cThis command is blocked during an event. To leave the event use &a/event leave&c."
inventory-message: "[Event] &cYour inventory must be empty for you to join the event."
invalid-argument: "You're using this command wrongly. Use /event to join an event and /event leave to leave an event."
player-join-message: "&a&l+ &r&f%player%"
player-leave-message: "&4&l- &r&f%player%"
inventory-error-message: "&c[Event] Error trying to save/load your inventory. Report this error to an admin."
inventory-login-message: "&b[Event] Your inventory was restored from the last event you've participated."
player-inventory-error:  "&b[Surf Events] &cPlayer inventory contains items. Please inform this player to empty their inventory."
player-not-found: "&b[Surf Events] &cPlayer not found."
new-event-created: "&b[Surf Events] &fNew &d%event_type% &fevent created with name %event_name%&f. Now you need to edit the game file inside the &a&ogames&r &ffolder."
next-event-message: "The next event is %event_name%, which will occur aat %time%"
same-world-multiverse-message: "&cYou can't join an event while in this world."
schedule-inventory-title: "Scheduled Events"
schedule-previous-page: "Previous Page"
schedule-next-page: "Next Page"
event-full-message: "&cThis event is already full."
spectator-message: "&chey, you can not go too far away!"

#configuration
allowed-commands: ["tell", "event"]
use-scoreboards: true
teleport-back: false
use-minimessage: false
save-inventories: true
remove-exp: false
inventory-login-message-delay: 3
command-prizes-delay: 5
enable-schedule-viewer: true
update-gamefiles: true
allow-join-when-full: false
debug-messages: true
use-custom-health: false
health-value: 20.0
clear-items-on-join: true
event-list-display-filename: true


players-alive-scoreboard: "&3Remaining"

#Location to teleport back the players when they are eliminated or leave the event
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

#Placeholders
no-game-placeholder: "No Game running"
monday: "Monday"
tuesday: "Tuesday"
wednesday: "Wednesday"
thursday: "Thursday"
friday: "Friday"
saturday: "Saturday"
sunday: "Sunday"
random-name: "&bRandom"
random-event-icon: "END_CRYSTAL"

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

discord-integration:
  enabled: false
  web-hook: "paste-the-url-here"
  send-starting-message: true
  starting-message: "%event% event is starting in our server."
  send-next-event-message: true
  next-event-message: "A %event% event is going to start in 5 minutes. Make sure to be online to participate!"
