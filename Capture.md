### Game overview ###
In this minigame, there will be two teams, red and blue. The players will be sorted between these two teams, and them the game will start. The objective here is to capture all the enemies to your base, which will make your team receive one point. You can also save your allies if they are captured by right clicking on them when they are inside the prison (other team base) and bring them to your base.

---
# Event Configuration Guide

This section provides an overview of the configurable settings for your event system, including locations, messages, prizes, commands, boss bar settings, boolean options, values, music, and other configurations.

## Locations

- **Lobby**: The location where players will be teleported when using `/event`.
- **Entrance**: The location where players will be teleported when the event starts. This only applies if `teleport-to-entrance` is set to `true`.
- **Spectators**: The location where eliminated players will be teleported. This only applies if `spectator-mode` is enabled.
- **Entrance 1**: Spawn location of the Red team.
- **Entrance 2**: Spawn location of the Blue team.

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
- **Team Selected Message**: Displayed when a player joins a team.
- **Already in This Team Message**: Displayed when a player attempts to join a team they are already part of.
- **Cancel Capture Message**: Displayed when a player stops being captured.
- **Cannot Leave Prison Message**: Displayed when a player tries to leave the prison area.
- **Capturing Message**: Displayed when someone is capturing a player.
  - **Placeholders:** `%capturer%`, `%captured%`
- **Captured Message**: Displayed when a player is successfully captured.
  - **Placeholders:** `%capturer%`, `%captured%`
- **Saving Message**: Displayed when someone is saving a captured player.
  - **Placeholders:** `%player%`
- **Saved Message**: Displayed when someone successfully saves a captured player.
  - **Placeholders:** `%saver%`, `%player%`
- **Actionbar Message**: Displayed in the action bar when a player is being captured.
  - **Placeholders:** `%time%`
- **Team Won Round Message**: Displayed when a team wins the round.
  - **Placeholders:** `%team_name%`
- **Team 1 Name**: Name of the Red team.
- **Team 2 Name**: Name of the Blue team.
- **Team 1 Spawn Block**: Type of block used for the Red team’s prison floor.
- **Team 2 Spawn Block**: Type of block used for the Blue team’s prison floor.
- **Eliminated to Balance Message**: Displayed when a player is kicked to balance the number of players.
  - **Only applies if `kick-if-uneven` is `true`.**

## Boolean Options

- **Spectator Mode**: Allows eliminated players to spectate the event.
- **Enable Team Selection**: Allows players to select their teams.
- **Kick If Uneven**: Kicks players when the game starts if there is an odd number of players.

## Values

- **Announcements**: The number of announcement messages displayed before starting the event.
- **Announcement Time**: The time interval between each announcement message.
- **Minimum Players**: The minimum number of players required to start the event.
- **Skip to Starting With**: Skips to the warmup phase when this player count is reached.
- **Starting Time Delay**: The duration of the warmup phase.
- **Score to Win**: The number of points a team needs to win.
- **Capturing Time**: The time limit for capturing a player. If the capturer does not bring the player to their base within this time, the player is freed.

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
- **/capture (event-name) setupkit**

Example image of a team base:
![base](https://i.imgur.com/9CMujok.png)

The player will mount you when you are capturing them:
![capturing](https://i.imgur.com/xT3pEN8.png)