### Game overview ###
In this minigame, the players must compete to reach the sign before the others. You can use your own creativity to develop diverse parkour jumps and obstacles.

Example of sign:

![sign example](https://i.imgur.com/2HGYWqV.png)

---
# Event Configuration Guide

This section provides an overview of the configurable settings for your event system, including locations, messages, prizes, commands, boss bar settings, boolean options, values, music, and other configurations.

## Messages

- **Display Name**: The name displayed in the `/events` viewer.
- **Display Icon**: The icon displayed in the `/events` viewer.
- **Display Description**: The description displayed in the `/events` viewer.
- **Scoreboard Title**: The title of the sidebar scoreboard.
- **Join Message**: The message sent to players when they join the event.
- **Starting Message**: The message sent to players when the event starts.
- **Sign Lines**: The lines of the clicking sign required to finish the parkour.

## Boolean Options

- **Spectator Mode**: Allows players to spectate the event after being eliminated.
- **Eliminate Water**: Determines if players should be eliminated when they touch water.

## Values

- **Announcements**: The number of announcement messages displayed before starting the event.
- **Announcement Time**: The time interval between each announcement message.
- **Minimum Players**: The minimum number of players required to start the event.
- **Skip to Starting With**: Skips to the warmup phase when this player count is reached.
- **Starting Time Delay**: The duration of the warmup phase.
- **Time Limit**: The time limit to finish the parkour.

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
