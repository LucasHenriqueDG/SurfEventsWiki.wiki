### Game overview ###
A random block is going to be selected to become a snow block until every block turns into snow, them, a red wool block is going to appear somewhere, the first player to reach that red wool block is going to be the winner.

The blocks that turn into snow will temporarily dissapear, and them the next time they will be back as a snow block. As the game advances, more and more blocks will turn into snow blocks, making the game more difficult, until there are no blocks left (all have turned into snow blocks). When that happens, the red wool block will appear on the place of some snow block.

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
- **Red Wool Message**: Displayed when the red wool appears.
- **Warmup Message**: Displayed when the game starts.

## Boolean Options

- **Spectator Mode**: Allows eliminated players to spectate the event.
- **Teleport to Entrance**: Teleports players to the entrance when the event begins.

## Values

- **Announcements**: The number of announcement messages displayed before starting the event.
- **Announcement Time**: The time interval between each announcement message.
- **Minimum Players**: The minimum number of players required to start the event.
- **Skip to Starting With**: Skips to the warmup phase when this player count is reached.
- **Starting Time Delay**: The duration of the warmup phase.
- **Time**: The time for the next block to turn into snow.
- **Safe Interval**: The time for blocks to reappear.
- **Warmup Time**: The time for snow blocks to disappear when the game begins.
- **Red Wool Time**: The time limit to reach the red wool.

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

### Saving the arena ###
For the map to be saved, you must use the following command, **ONLY** after having set up the corner locations on the minigame file:
- **/frog (event-name) setuparena**

That will save the blocks inside the regions between the two corners. The only type of block that can't be used is the snow block.

A frog arena must look like something like this:
![Frog arena](https://i.imgur.com/2LGgEjK.png)