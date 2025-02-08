### Game overview ###
In this minigame, there will be two teams, red and blue. The players will be sorted between these two teams, and them the game will start. The objective here is to capture the sheep and bring them to your base, which will make your team receive some points based on the sheep color. You can also steal sheep from the enemy's base, and must keep your sheep in yours. The team with the highest score by the end of the game will be the winner.

---
# Event Configuration Guide

This section provides an overview of the configurable settings for your event system, including locations, messages, prizes, commands, boss bar settings, boolean options, values, music, and other configurations.

## Locations

- **Lobby**: The location where players will be teleported when using `/event`.
- **Entrance**: The location where players will be teleported when the event starts. This only applies if `teleport-to-entrance` is set to `true`.
- **Spectators**: The location where eliminated players will be teleported. This only applies if `spectator-mode` is enabled.
- **Entrance 1**: The spawn location of the red team.
- **Entrance 2**: The spawn location of the blue team.

## Messages

- **Display Name**: The name displayed in the `/events` viewer.
- **Display Icon**: The icon displayed in the `/events` viewer.
- **Display Description**: The description displayed in the `/events` viewer.
- **Scoreboard Title**: The title of the sidebar scoreboard.
- **Join Message**: The message sent to players when they join the event.
- **Starting Message**: The message sent to players when the event starts.
- **Announce Message**: The message displayed to players when announcing the event.
  - **Placeholders:** `%surfevents_current_game%`
- **Team Full Message**: Displayed when a player tries to join a full team.
- **Team Selected Message**: Displayed when a player successfully joins a team.
- **Already in This Team Message**: Displayed when a player attempts to join a team they are already part of.
- **Team 1 Name**: Name of the RED team.
- **Team 2 Name**: Name of the BLUE team.
- **Eliminated to Balance Message**: Displayed when a player is kicked to balance teams (only if `kick-if-uneven` is enabled).

## Boolean Options

- **Spectator Mode**: Allows eliminated players to spectate the event.
- **Enable Team Selection: Allows the players to select their teams.
- **Kick If Uneven**: Kicks a player if there is an odd number of participants when the event starts.

## Values

- **Announcements**: The number of announcement messages displayed before starting the event.
- **Announcement Time**: The time interval between each announcement message.
- **Minimum Players**: The minimum number of players required to start the event.
- **Skip to Starting With**: Skips to the warmup phase when this player count is reached.
- **Starting Time Delay**: The duration of the warmup phase.
- **Time**: The total event playtime.
- **Invincible Time**: The duration of invincibility after respawning.
- **Sheep Spawn Delay**: The delay before spawning the next sheep.
- **Blue Points**: The number of points awarded for capturing blue sheep (least rare).
- **Green Points**: The number of points awarded for capturing green sheep (second least rare).
- **Red Points**: The number of points awarded for capturing red sheep (second most rare).
- **Purple Points**: The number of points awarded for capturing purple sheep (most rare).

## BossBar Settings

- **BossBar Message**: The waiting time BossBar message displayed.
  - **Placeholders:** `%delay%`, `%remaining_players%`
- **BossBar Starting Message**: The warmup time BossBar message displayed.
  - **Placeholders:** `%delay%`
- **BossBar Color**: The color of the BossBar.

## Prize

- **Money Prize**: The amount of money winners will receive.

## Commands

- **Command Prizes**: Commands executed for all winners.
  - **Placeholders:** `%player%`
- **Command on Join**: Commands executed for every player that joins the event.
  - **Placeholders:** `%player%`

## Music Settings

- **Play Music**: Plays a custom song during the event.
- **Music**: The song that will be played.
  - If using a custom song, enter the filename from your music directory.
- **Is Music Custom**: Specifies whether the song is a custom `.nbs` song.
  - Requires NoteBlockAPI.

---

---
### Setting up the kit ###
To setup the items that the players are going to receive during the pvp, you must take them within your inventory, and them use the command:
- **/sheepwars (event-name) setupkit**

---
### Setting up the sheep spawn locations ###
To setup the locations where the sheep are going to spawn, you can use the command:
- **/sheepwars (event-name) setuplocations**
