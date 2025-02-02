### Game overview ###
In this game, a random wool block is going to appear on the players inventory, and they must stando above this block to avoid falling and being eliminated. The last player standing will be the winner, or, if at the end of the round no players are left, there will be no winners.

The time for the players to try to find the sorted block will decrease as the game keeps running.

---
# Event Configuration Guide

This section provides an overview of the configurable settings for your event system, including locations, messages, prizes, commands, boss bar settings, boolean options, values, music, and other configurations.

## Locations

- **Lobby**: The location where players will be teleported when using `/event`.
- **Entrance**: The location where players will be teleported when the event starts. This only applies if `teleport-to-entrance` is set to `true`.
- **Spectators**: The location where eliminated players will be teleported. This only applies if `spectator-mode` is enabled.
- **Corner 1**: The first corner location of the blocks. Stand above the corner to set up.
- **Corner 2**: The second corner location of the blocks. Stand above the corner to set up.

## Messages

- **Display Name**: The name displayed in the `/events` viewer.
- **Display Icon**: The icon displayed in the `/events` viewer.
- **Display Description**: The description displayed in the `/events` viewer.
- **Announce Message**: The message displayed to players when announcing the event.
  - **Placeholders:** `%surfevents_current_game%`
- **Join Message**: The message sent to players when they join the event.
- **Starting Message**: The message sent to players when the event starts.
- **Scoreboard Title**: The title of the sidebar scoreboard.

## Prize

- **Money Prize**: The amount of money winners will receive.

## Commands

- **Command Prizes**: Commands executed for all winners.
  - **Placeholders:** `%player%`
- **Command on Join**: Commands executed for every player that joins the event.
  - **Placeholders:** `%player%`

## BossBar Settings

- **BossBar Message**: The waiting time BossBar message displayed.
  - **Placeholders:** `%delay%`, `%remaining_players%`
- **BossBar Starting Message**: The warmup time BossBar message displayed.
  - **Placeholders:** `%delay%`
- **BossBar Color**: The color of the BossBar.

## Boolean Options

- **Spectator Mode**: Allows eliminated players to spectate the event.
- **Use Schematics**: Uses custom schematics instead of random patterns.
  - If enabled, ensure that schematics are properly set up for the arena.
- **Teleport to Entrance**: Teleports players to the entrance when the event begins.

## Values

- **Announcements**: The number of announcement messages displayed before starting the event.
- **Announcement Time**: The time interval between each announcement message.
- **Minimum Players**: The minimum number of players required to start the event.
- **Skip to Starting With**: Skips to the warmup phase when this player count is reached.
- **Starting Time Delay**: The duration of the warmup phase.
- **Starting Time**: The duration before blocks disappear after players receive their color block.
- **Safe Interval**: The time before blocks reappear after disappearing.
- **Time Limit**: The minimum duration of the game.
  - It is not recommended to set this below 0.5.

## Music Settings

- **Play Music**: Plays a custom song during the event.
- **Music**: The song that will be played.
  - If using a custom song, enter the filename from your music directory.
- **Is Music Custom**: Specifies whether the song is a custom `.nbs` song.
  - Requires NoteBlockAPI.

## Other Settings

- **Schematics**: If `use-schematics` is enabled, list the schematics to use.

---

This guide outlines all available configuration options to help you customize and manage your event system efficiently.

