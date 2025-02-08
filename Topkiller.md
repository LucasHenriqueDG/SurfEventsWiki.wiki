### Game overview ###
This is a pvp minigame, where the players mus try to kill as many players as possible. The player with the most kills at the end of the time is going to be the winner. If there is a draw, all the players with the same amount of points will be teleported to the entrance location, and them the next one to kill another player is going to be the winner.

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
- **Final Kill Message**: The message displayed when there is a tie at the end of the game time.
- **Kill Message**: The message displayed when a player kills another.
  - **Placeholders**: `%killer%`, `%killed%`

## Boolean Options

- **Spectator Mode**: Should players be able to spectate the event after being eliminated?

## Values

- **Announcements**: The number of announcement messages displayed before starting the event.
- **Announcement Time**: The time interval between each announcement message.
- **Minimum Players**: The minimum number of players required to start the event.
- **Skip to Starting With**: Skips to warmup when this player count is reached.
- **Starting Time Delay**: The duration of the warmup phase.
- **Game Playtime**: The total duration of gameplay before the event ends.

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

## Kit ##
- You can add a special kit for the players to receive during the pvp.

---

### Spawn locations setup ###
This game requires a special setup to work. After modifying the minigame file inside the games directory, you must use the following command to add the spawn locations:
- **/topkiller (event-name) setuplocations**

After that, you must go to the location that you want to add, and just type "add" on chat. You can add as many locations as you want to, but keep in mind that if there are more players than locations when the game begins, some players are going to be eliminated and will not be able to play.
When you are finished adding the spawn locations, just type "done" on chat, a json file is going to be created inside the "data" directory.