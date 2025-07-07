Here is a list of available command on the plugin, and their description:

## Event Command ##

### For Players ###
- **/event**: Used by players to join an event. (Require permission surfevents.play)
- **/event leave**: Used by players to leave the current event.
- **/events**: Used to see the schedule for events
### For Admins (Require permission surfevents.adm) ###

- **/surfevents**: Shows a help message.
- **/event menu**: Opens the general menu
- **/event list**: Opens a GUI listing all available minigame files loaded. You can start events from that GUI or edit them.
- **/event start (event-name)**: Used by admins to start a specific event. (you can let players use giving the "surfevents.start" permission)
- **/event forcestart**: Force the current minigame to start (if the minimum players are waiting for the game).
- **/event cancel**: Cancel the current event.
- **/event reload**: Used by admins to reload the game files.
- **/event create (event-type) (event-name)**: Create a new minigame file.
- **/event edit (event-name)**: Opens the in-game editor for this game.
- **/event forcejoin (player-name)**: Tries to force a player to join the current event.
- **/event kick (player-name)**: Kick the player from the current event.
- **/event schedule**: Toggles the schedule system on and off 
- **/event stats**: Used to check quickly some statistics about a player, or to add/remove wins for them. 
- **/event forcewin (player-name)**: Command used to force an event to finish with a specific winner.
## Specific commands for each minigame ##

Some minigames require a special setup, to configurate their spawn locations, items, etc. These minigames are **fight, frog, horserace, quake, skywars, speedbuilders and topkiller**.

To check their specific commands, look into their wiki section.