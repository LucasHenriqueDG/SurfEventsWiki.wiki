### MiniMessage support ###

You can choose to use minimessage instead of the legacy codes, just set "use-minimessage: true" inside the config.yml. You can't use both minimessage and legacy codes "&" simultaneously.
Item names (in the bomberman game for example) and sidebars currently don't support minimessage format on this plugin, so you must use the legacy codes.

---

### Schedule system ###
 You can schedule the time the events are going to begin in the config.yml. The default config is:

schedule:
  - "event1,19:00,everyday"  #This event will run everyday, at 7pm
  - "event2,13:00,sunday"    #This event will run only at sundays, at 1pm
  - "event3,14:00"           #This event will run everyday, at 2pm

Replace "event1", "event2" and "event3" with the event name of the minigame, and the time with the corresponding time desired. You can also set the name as "random" to start a random event.

You can toggle the schedule system using the command **/event schedule**

Player can see the schedule using **/events**

## Rewards ##

You can give players rewards at the end of each minigame.

**Running commands:**
- You can place commands to be run for each winner, use the **%player%** placeholder to replace the player name.
- You can also run commands when a player joins an event, placing them on the "command-on-join" list. You can also use the **%player%** placeholder here.

**Economy**
- You can give a economy prize directly using **Vault** and an economy plugin.

---

## PlaceholderAPI support ##

- %surfevents_current_game%: Displays the current game display name
- %surfevents_players_playing%: Displays the current game total amount of players playing


---

## NoteBlockAPI support ##


You can play custom nbs songs during your events, here's how you can enable that:

- First, download and install in your server [NoteBlockAPI](https://www.spigotmc.org/resources/noteblockapi.19287/).
- Restart your server, and then enable the "is-music-custom" option in your gamefile.
- Now download some songs you would like to, paste them in the "music" directory, and in your gamefile, paste the full name of the file, containing the .nbs, for example: "music: mymusic1.nbs"
- Now you have a custom song playing :)
