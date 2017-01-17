# Hotspot Commands (in-game only):

***

### `!hotspot <message>`
Create a hotspot at your current position with a message.

### `!hotspots <player>`
List your own hotspots.  Admins can list another player's hotspots.

### `!resize hotspot <hotspot number from list> size <size>`
Change a hotspot's radius to a max of 10 (no max size for admins).
eg. `!resize hotspot 3 size 5`.  See `!hotspots `to get the list of hotspots.

### `!move hotspot <hotspot number from list>`
Move a hotspot to your current position.

### `!delete hotspots <player>`
Players can only delete their own hotspots but admins can add a player name or id to delete their hotspots.

### `!delete hotspot <hotspot number from list>`
Delete a hotspot by its number.

### `!hotspot <number of hotspot> action <pm/tele/drop/spawn> <location name/spawn list>`

Change a hotspot's action.  The default is to just pm the player but it can also teleport them somewhere, spawn something or buff/debuff the player.

If spawning items or entities use the format `item name,quantity|item name,quantity|etc or entity id, entity id, entity id, etc`