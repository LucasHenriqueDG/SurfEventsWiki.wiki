### Game overview ###
In this game, the players must use their bombs to eliminate the other players, the bombs can also break some specific blocks, and some perks can be found through the game, like extra bombs, extra power, shovel for moving bombs, etc.

The available perks are:
- extra bomb: The player can place more than one bomb per time
- extra power: Increases the range of the players bomb by 1
- shovel: the player can use the shovel to move bombs (even through barrier blocks)
- boots: the player can kick a bomb away.
- extra life: The player will receive an extra life, and after being damaged will be immune for 5 seconds.
- speed: the player gets speed 2 effect.
- blindness: THe player will get blindness effect for 7 seconds.
- landmine: The player will be able to place landimnes. The player will receive his landmine back when the last one he placed is activated. The landmines are cummulative, which means if the player finds another one, he will be able to place two landmines at the same time.

In the following image, the "wall-block" is the oak log, and the barrier blocks are the iron blocks:
![Bomberman arena](https://i.imgur.com/cgNogbE.png)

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
- **Scoreboard Title**: The title of the sidebar scoreboard.
- **Join Message**: The message sent to players when they join the event.
- **Starting Message**: The message sent to players when the event starts.
- **Announce Message**: The message displayed to players when announcing the event.
  - **Placeholders:** `%surfevents_current_game%`
- **Extra Bomb Message**: Displayed when a player receives an extra bomb.
- **Extra Landmine Message**: Displayed when a player receives an extra landmine.
- **Extra Power Message**: Displayed when a player receives a power perk.
- **Shovel Message**: Displayed when a player receives a moving bomb perk.
- **Boots Message**: Displayed when a player receives a kicking bomb perk.
- **Extra Life Message**: Displayed when a player receives an extra life.
- **Speed Message**: Displayed when a player receives a speed perk.
- **Blind Message**: Displayed when a player gets a blindness item.
- **Life Lost Message**: Displayed when a player loses one of their lives.
- **Shovel Name**: The name of the shovel item.
- **Boots Name**: The name of the boots item.
- **Landmine Name**: The name of the landmine item.
- **Bomb Name**: The name of the bomb item.
- **Block**: The type of block that will be destroyable.
- **Barrier Block**: The block used inside the arena that will not be destroyable.
- **Wall Block**: The block that will surround the arena.

## Boolean Options

- **Spectator Mode**: Allows eliminated players to spectate the event.

## Values

- **Announcements**: The number of announcement messages displayed before starting the event.
- **Announcement Time**: The time interval between each announcement message.
- **Minimum Players**: The minimum number of players required to start the event.
- **Skip to Starting With**: Skips to the warmup phase when this player count is reached.
- **Starting Time Delay**: The duration of the warmup phase.
- **Blocks Percentage**: The percentage of blocks that will fill the arena when the game begins.
- **Bomb Time**: The time before bombs explode.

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



