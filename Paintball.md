### Game overview ###
In this minigame, there will be two teams, red and blue. The players will be sorted between these two teams, and them a paintball game will start. Using the weapon item, the players can launch snowballs to hit other players and make points. The team with more points at the end of the time will be the winner.

---
# Event Configuration Guide

This section provides an overview of the configurable settings for your event system, including locations, messages, prizes, commands, boss bar settings, boolean options, values, music, and other configurations.

## Messages

- **Display Name**: The name displayed in the `/events` viewer.
- **Display Icon**: The icon displayed in the `/events` viewer.
- **Display Description**: The description displayed in the `/events` viewer.
- **Announce Message**: The message displayed to players when announcing the event.
  - **Placeholders**: `%surfevents_current_game%`
- **Scoreboard Title**: The title of the sidebar scoreboard.
- **Join Message**: The message sent to players when they join the event.
- **Starting Message**: The message sent to players when the event starts.
- **Last Kill Message**: The message displayed when both teams have the same score when the time limit is reached.
- **Team Full Message**: The message displayed when attempting to join a team that is full.
- **Team Selected Message**: The message displayed when you join a team.
- **Already in This Team**: The message displayed when trying to join a team you're already in.
- **Kill Message**: The message displayed when a player shoots another.
  - **Placeholders**: `%shooter%`, `%target%`
- **Team 1 Name**: The name of the RED team.
- **Team 2 Name**: The name of the BLUE team.
- **Weapon**: The item used to shoot snowballs.
- **Eliminated to Balance Message**: The message displayed when a player is kicked to balance the teams (only if `kick-if-uneven` is true).
- **Weapon Name**: The display name of the weapon item.

## Boolean Options

- **Spectator Mode**: Allows players to spectate the event after being eliminated.
- **Kick If Uneven**: Kicks players when the game starts if there is an odd number of players.

## Values

- **Announcements**: The number of announcement messages displayed before starting the event.
- **Announcement Time**: The time interval between each announcement message.
- **Minimum Players**: The minimum number of players required to start the event.
- **Skip to Starting With**: Skips to the warmup phase when this player count is reached.
- **Starting Time Delay**: The duration of the warmup phase.
- **Time**: The event's playtime.
- **Invincible Time**: The invincible time after being respawned.
- **Weapon Cooldown**: The cooldown time to shoot again (set in ticks: 20 ticks = 1 second).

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
- **Entrance 1**: Spawn location of the red team.
- **Entrance 2**: Spawn location of the blue team.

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
