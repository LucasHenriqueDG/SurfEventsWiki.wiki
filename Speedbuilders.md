### Game overview ###
A random build wil be shown for all the players, after that, they will have to try to replicate the build the most accurate way possible. At the end of each round, the player with the worst accuracy is going to be eliminated. The last player remaining is going to be the winner.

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
- **Player Percentage Message**: The message sent to players showing their building accuracy.
  - **Placeholders**: `%percentage%`
- **Loser Message**: The message displayed to the worst builder(s) of the current round.
  - **Placeholders**: `%player%`, `%percentage%`
- **Best Player Message**: The message displayed to the best builder(s) of the current round.
  - **Placeholders**: `%player%`, `%percentage%`
- **Remaining Time ActionBar**: The ActionBar timer message.
  - **Placeholders**: `%time%`
- **Checking Player Message**: The message sent to players when their building is being checked.
- **Starting Round Message**: The message sent to players when a new round starts.
- **Remember Build Message**: The message sent to players when a new building is displayed.
- **Build Time Finished Message**: The message sent to players when the building time is over.
- **Not Enough Arenas Message**: The message displayed when there are not enough spawn locations for the player.

## Boolean Options

- **Spectator Mode**: Should players be able to spectate the event after being eliminated?
- **Duo Mode**: Should players play in duos instead of solo?

## Values

- **Announcements**: The number of announcement messages displayed before starting the event.
- **Announcement Time**: The time interval between each announcement message.
- **Minimum Players**: The minimum number of players required to start the event.
- **Skip to Starting With**: Skips to the warmup phase when this player count is reached.
- **Starting Time Delay**: The duration of the warmup phase.
- **Time**: The time limit to finish the building.
- **Radius**: The maximum distance a player can build from the center location of their arena.
  - **Note**: The height is double its distance.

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
- **Setup Center**: The center location to create your builds.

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
- **/speedbuilders (event-name) setuplocations**

After that, you must go to the location the player is going to spawn **(make sure the distance is not greater than the radius + 5)**, and them, go to the center location corresponding to the building area for the player (see the example in the image bellow, the center location must be above the green terracota):

![image](https://i.imgur.com/PyS0QXB.png)

When you are finished, just type "done" on chat. Keep in mind that if there are more players than arenas when the game begins, the remaining players are going to be eliminated.

### Adding the builds ###
For the minigame to work, you must manually add the buildings that are going to be shown. For that, you are going to use the setup-center location and the radius as parameters to add new buildings.
You must build something in that region, and them, use the command:
- **/speedbuilders (event-name) savenew (build-name)**

replace (build-name) with any string you want.
You can check if the build was saved correctly by using the command:

- **/speedbuilders (event-name) check (build-name)**

Add as many builds as you can. 

If you want to remove a build, you can either remove its file inside the data directory, or using the command:
- **/speedbuilders (event-name) delete (build-name)**