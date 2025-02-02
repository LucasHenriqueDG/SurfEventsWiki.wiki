### Game overview ###
The players must run to the other side of the glass field before the time limit. The game finish if there is only one player left at the end of the round, or if the game reaches level 20.

Game arena example (you must ensure that the entrance is near the corner1)
![game arena](https://i.imgur.com/0WGFrIh.png)

---
# Event Configuration Guide

This section provides an overview of the configurable settings for your event system, including locations, messages, prizes, commands, boss bar settings, boolean options, values, music, and other configurations.

## Locations

- **Lobby**: The location where players will be teleported when using `/event`.
- **Entrance**: The location where players will be teleported when the event starts. This only applies if `teleport-to-entrance` is set to `true`.
- **Spectators**: The location where eliminated players will be teleported. This only applies if `spectator-mode` is enabled.
- **Corner 1**: First corner location of the blocks. Stand above the corner to set up.
- **Corner 2**: Second corner location of the blocks. Stand above the corner to set up.

## Messages

- **Display Name**: The name displayed in the `/events` viewer.
- **Display Icon**: The icon displayed in the `/events` viewer.
- **Display Description**: The description displayed in the `/events` viewer.
- **Scoreboard Title**: The title of the sidebar scoreboard.
- **Join Message**: The message sent to players when they join the event.
- **Starting Message**: The message sent to players when the event starts.
- **Announce Message**: The message displayed to players when announcing the event.
  - **Placeholders:** `%surfevents_current_game%`
- **Level Message**: Displayed when a new level begins.
- **Interval Message**: Displayed when a level ends.
- **Action Bar**: Action bar timer message.
  - **Placeholders:** `%time%`

## Boolean Options

- **Spectator Mode**: Allows eliminated players to spectate the event.
- **Require Level 20**: Players must reach level 20 to win.
  - If false, the game can end before that.
- **Teleport to Entrance**: Teleports players to the entrance when the event begins.

## Values

- **Announcements**: The number of announcement messages displayed before starting the event.
- **Announcement Time**: The time interval between each announcement message.
- **Minimum Players**: The minimum number of players required to start the event.
- **Skip to Starting With**: Skips to the warmup phase when this player count is reached.
- **Starting Time Delay**: The duration of the warmup phase.
- **Difficulty**: The percentage of blocks that turn into air each round.
  - The recommended value is the default.
- **Wall Height**: The height of the walls.
- **Level Time**: The time players have to cross the glass field.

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

