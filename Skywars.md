### Game overview ###
A classic skywars minigame. You can set regular and center chests, with different loots, the loots are going to be randomized.

---
# Event Configuration Guide

This guide provides an overview of the configurable settings for your event system, including messages, boolean options, values, boss bar settings, locations, commands, and other configurations.

## Messages

- **Display Name**: The name displayed in the `/events` viewer.
- **Display Icon**: The icon displayed in the `/events` viewer.
- **Display Description**: The description displayed in the `/events` viewer.
- **Announce Message**: The message displayed to players when announcing the event.
  - **Placeholders**: `%surfevents_current_game%`
- **Scoreboard Title**: The title of the sidebar scoreboard.
- **Join Message**: The message sent to players when they join the event.
- **Starting Message**: The message sent to players when the event starts.
- **Duo Damage Message**: The message displayed when a player tries to hit their ally.
- **Not Enough Arenas Message**: The message displayed when there are not enough spawn locations for a player.
- **Outside Arena Message**: The message displayed when a player tries to go outside the arena limits.
- **player-death-message**: Message displayed when a player kills another one.
  - **Placeholders**: %player%, %damager%
- **player-death-message-nokill**: Message displayed when a player kills dies by unknown cause.
  - **Placeholders**: %player%

## Boolean Options

- **Spectator Mode**: Should players be able to spectate the event after being eliminated?
- **Duo Mode**: Should players play in duos instead of solo?
- **Use Schematic System**: If true, the plugin will use WorldEdit to paste the map every time the event starts.
  - **Note**: Not recommended for big maps. Set this value to `false` if you want the plugin to handle it instead.

## Values

- **Announcements**: The number of announcement messages displayed before starting the event.
- **Announcement Time**: The time interval between each announcement message.
- **Minimum Players**: The minimum number of players required to start the event.
- **Skip to Starting With**: Skips to the warmup phase when this player count is reached.
- **Starting Time Delay**: The duration of the warmup phase.
- **Radius**: The distance from the entrance to set the arena limit.
- **Center Chests Distance**: The distance from the entrance to a chest to be considered a center chest.

## BossBar Settings

- **BossBar Message**: The waiting time BossBar message displayed.
  - **Placeholders**: `%delay%`, `%remaining_players%`
- **BossBar Starting Message**: The warmup time BossBar message displayed.
  - **Placeholders**: `%delay%`
- **BossBar Color**: The color of the BossBar.

## Locations

- **Lobby**: The location where players will be teleported when using `/event`.
- **Entrance**: The location where players will be teleported when the event starts. This only applies if `teleport-to-entrance` is set to `true`.
- **Spectators**: The location where eliminated players will be teleported. This only applies if `spectator-mode` is enabled.

## Prize

- **Money Prize**: The amount of money the winners will receive.

## Commands

- **Command Prizes**: Commands executed for all winners.
  - **Placeholders**: `%player%`
- **Command on Join**: Commands executed for every player that joins the event.
  - **Placeholders**: `%player%`

## Music Settings

- **Play Music**: Plays a custom song during the event.
- **Music**: The song that will be played.
  - If using a custom song, enter the filename from your music directory.
- **Is Music Custom**: Specifies whether the song is a custom `.nbs` song.
  - Requires NoteBlockAPI.

---

 ### Spawn locations setup ###
This game requires a special setup to work. After modifying the minigame file inside the games directory, you must use the following command to add the spawn locations:
- **/skywars (event-name) setuplocations**

After that, you must go to the location that you want to add, and just type "add" on chat. You can add as many locations as you want to, but keep in mind that if there are more players than locations when the game begins, some players are going to be eliminated and will not be able to play.
When you are finished adding the spawn locations, just type "done" on chat, a json file is going to be created inside the "data" directory.

### Adding chest loots ###
You must add your items for the chest loots, this is an easy task. Basically, you must take within your inventory some items you want to add to the loot, and use the command:
- **/skywars (event-name) add (chest-type)**
where **(chest-type)** can be either **regular** or **center**
The amount of items are going to be considered, so if you have 64 arrows in a single slot of your inventory when using the command, the chest will be able to generate a loot with 64 arrows.
You can separate the items in different ammounts, just like the image bellow:

![loot example](https://i.imgur.com/rESqdG7.png)

You can use the command **multiple times**, which means you are not limited to your inventory size to add the loot items. If you have added something you want to remove, you gonna need to delete the file and them create a new loot.

### Restoring the map ###
After the event is finished, a task will remove all the blocks placed, and them restore the original blocks broken. This task doesn't deppend on worldedit, which means you don't need worldedit installed for the map to be restored, however this method has a limitation:
- if you are not using worldedit to restore the map, you can't have liquids in the original map (that doesn't mean you cant place liquids during the event).

If you have worldedit, You must use the following command to save the original map to a schematic file:
- **/skywars (event-name) setupmap**
You should use this command ONLY after configurating the entrance and radius values inside the minigame file, because the map is going to be save based on these values.