### Game overview ###
Players can break blocks using their hands, or, if enabled, by shooting arrows. If a player don't break any blocks, he will lose life points, to regenate life players must break blocks. You must avoid falling into the void. The last player remaining is going to be the winner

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
- **Blocks**: The list of breakable blocks if `break-all-blocks` is set to false.

## Boolean Options

- **Spectator Mode**: Should players be able to spectate the event after being eliminated?
- **Teleport to Entrance**: Should players be teleported to the entrance when the event begins?
- **Break All Blocks**: Are all blocks breakable during the event?
- **Give Bow**: Should players receive a bow that destroys a 3x3 area when shot?

## Values

- **Announcements**: The number of announcement messages displayed before starting the event.
- **Announcement Time**: The time interval between each announcement message.
- **Minimum Players**: The minimum number of players required to start the event.
- **Skip to Starting With**: Skips to warmup when this player count is reached.
- **Starting Time Delay**: The duration of the warmup phase.
- **Height**: The Y value threshold for eliminating players.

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

---

### Restoring the map ###
After the event is finished, a task will remove all the blocks placed, and them restore the original blocks broken.

For the restoration to occur, you must previously save the map. On the In-Game editor, click on the save game map icon:
![icon](https://i.imgur.com/Pz2V5hp.png)

Make sure to first have set up the corner1 and corner2 locations correctly, since the map will be restored based on these locations.
