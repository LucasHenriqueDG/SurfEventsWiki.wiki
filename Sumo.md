### Game overview ###
Two players will be sorted to battle against each other, trying to punch the enemy into the void.
**Damage is disabled** in this event, the objective is to use the knockback to punch your enemy to the void.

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
- **Next Round Message**: The message displayed when a round begins.
  - **Placeholders**: `%player1%`, `%player2%`
- **Round Winner Message**: The message displayed when a round is finished.
  - **Placeholders**: `%winner%`

## Boolean Options

- **Spectator Mode**: Should players be able to spectate the event after being eliminated?

## Values

- **Announcements**: The number of announcement messages displayed before starting the event.
- **Announcement Time**: The time interval between each announcement message.
- **Minimum Players**: The minimum number of players required to start the event.
- **Skip to Starting With**: Skips to warmup when this player count is reached.
- **Starting Time Delay**: The duration of the warmup phase.
- **Height**: The Y value threshold for eliminating players.
- **Time Limit**: The maximum time allowed for a duel to finish.

## BossBar Settings

- **BossBar Message**: The waiting time BossBar message displayed.
  - **Placeholders**: `%delay%`, `%remaining_players%`
- **BossBar Starting Message**: The warmup time BossBar message displayed.
  - **Placeholders**: `%delay%`
- **BossBar Color**: The color of the BossBar.

## Locations

- **Lobby**: The location where players will be teleported when using `/event`.
- **Entrance**: The location where players will be teleported when the event starts. *(Only applies if `teleport-to-entrance` is `true`.)*
- **Spectators**: The location where eliminated players will be teleported. *(Only applies if `spectator-mode` is enabled.)*
- **Entrance 1**: The entrance location for the first player/duo.
- **Entrance 2**: The entrance location for the second player/duo.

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
### Setting up the kit ###
To setup the items that the players are going to receive during the battle (), you must take them within your inventory, and them use the command:
- **/sumo (event-name) setkit**