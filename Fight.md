### Game overview ###
This is basicaly a pvp tournament.
The players will be selected to fight between each other, until only one player last.

---
# Event Configuration Guide

This section provides an overview of the configurable settings for your event system, including locations, messages, prizes, commands, boss bar settings, boolean options, values, music, and other configurations.

## Locations

- **Lobby**: The location where players will be teleported when using `/event`.
- **Entrance**: The location where players will be teleported when the event starts. This only applies if `teleport-to-entrance` is set to `true`.
- **Spectators**: The location where eliminated players will be teleported. This only applies if `spectator-mode` is enabled.
- **Entrance 1**: Entrance location of the first player/duo.
- **Entrance 2**: Entrance location of the second player/duo.

## Messages

- **Display Name**: The name displayed in the `/events` viewer.
- **Display Icon**: The icon displayed in the `/events` viewer.
- **Display Description**: The description displayed in the `/events` viewer.
- **Scoreboard Title**: The title of the sidebar scoreboard.
- **Join Message**: The message sent to players when they join the event.
- **Starting Message**: The message sent to players when the event starts.
- **Announce Message**: The message displayed to players when announcing the event.
  - **Placeholders:** `%surfevents_current_game%`
- **Next Round Message**: Displayed when the round begins.
  - **Placeholders:** `%player1%`, `%player2%`
- **Round Winner Message**: Displayed when the round is finished.
  - **Placeholders:** `%winner%`
- **Duo Damage Message**: Displayed when a player attempts to hit their ally.

## Boolean Options

- **Spectator Mode**: Allows eliminated players to spectate the event.
- **Duo Mode**: Enables duo play instead of solo.

## Values

- **Announcements**: The number of announcement messages displayed before starting the event.
- **Announcement Time**: The time interval between each announcement message.
- **Minimum Players**: The minimum number of players required to start the event.
- **Skip to Starting With**: Skips to the warmup phase when this player count is reached.
- **Starting Time Delay**: The duration of the warmup phase.
- **Time**: The time limit for the duel to finish.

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
- **/fight (event-name) setkit**