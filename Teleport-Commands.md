# Teleport Commands:
### `!tele <name> delete`
Delete a teleport.
### `!tele <teleport name> private`
Make the teleport private.
### `!tele <name> public`
Make a teleport public so anyone can use it.
### `!tele <name> enable`
Enable a teleport that was disabled.
### `!tele <name> disable`
Disable a teleport to stop it triggering.
### `!tele <name> one way`
Make a teleport work in one direction only. Teleports are a pair of coordinates and the second coordinate placed is the destination.
### `!tele <name> two way`
Make a teleport work in both directions. After a short delay the player is teleported back if they don't move away.
### `!tele <name> owner <player>`
Assign ownership of a teleport to a player.  Only they and their friends can use it (and staff)
### `!enabletp <player>`
Allows a player to use teleport commands.  Only staff can specify a player, otherwise it defaults to whoever issued the command.
### `!disabletp <player>`
Prevent a player using teleport commands. They can type !enabletp any time. Only staff can specify a player, otherwise it defaults to whoever issued the command.
### `!set teleport cost <number>`
Set a price for all private teleporting (excludes public locations).  Players must have sufficient rTrBucks to teleport.

# Teleport In-Game Only:

***
### `!tele <player name>`
### `!tele <X coord> <Y coord> <Z coord>`
Teleport to a player or coordinates

### `!show (or hide) teleports`
If bot commands are hidden from chat, you can have the bot announce whenever a player teleports to a location (except !home).
### `!allow flying` NEVER USE THIS-Web
This disables the bot's hacker teleport detection.  You would want to do this if you allow creative mode or at least allow players to fly.
### `!disallow flying`
This enables the bot's hacker teleport detection.
### `!disable teleporting`
Set this if you do not want your players using teleport commands. Admins can still teleport.
### `!enable teleporting`
Set this if you want your players using teleport commands.  This is the default.

### `!fetch <player>`
Move a player to your current location.
### `!pack`
Teleport close to where you last died.
### `!stuck`
Teleport 2 metres up.  If !stuck is repeated the bot will try to teleport you nearby.
### `!return`
Teleport back to where you came from before your last teleport command.  Locations support a 2nd return if you teleport within the location more than once without leaving it.
### `!teleports`
List the teleports.  Players can only see public teleports.
### `!tele <name> start`
Create a teleport starting at your location or move an existing teleport's start to you.
### `!tele <name> end`
Complete a teleport ending at your location or move an existing teleport's end to you.