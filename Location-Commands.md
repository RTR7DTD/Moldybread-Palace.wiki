# Location Commands:

***

### `!location clear reset <name>`
Remove the reset zone flag.  Unless otherwise restricted, players will be allowed to place claims and setbase.
### `!location <name> clear`
Delete all random spawns for the location.
### `!location remove <name>`
Delete the location and all of its spawnpoints.
### `!location <name> pvp (or pve)`
Mark the location as a pvp or pve zone.
### `!location enable <name>`
Flag the location as enabled. Currently this flag isn't used and you can ignore this command.
### `!location disable <name>`
Flag the location as disabled. Currently this flag isn't used and you can ignore this command.
### `!location private <name>`
Flag the location as private.  Only staff will see it and be able to freely teleport to it.
### `!location public <name>`
Flag the location as public.  Everyone will see it with !locations. Other restrictions may prevent them going there.
### `!location set reset <name>`
Flag the location as a reset zone.  The bot will warn players not to build in it and will block !setbase and will remove placed claims of non-staff.
### `!lobby <player>`
If the lobby location exists, send the player to it. You can also do this to offline players, they will be moved to the lobby when they rejoin.
### `!location owner <player>`
Assign ownership of a location to a player.  They will be able to set protect on it and players not friended to them won't be able to teleport there.
### `!location allow base <name>`
Allow players to `!setbase` in the location.
### `!location disallow base <name>`
Block `!setbase` in the location.
### `!location <name> access <minimum access level>`
Set the minimum access level required to teleport to the location.
### `!location <name> size <number>`
Set the size of the location measured from its centre.  To make a 200 metre location set it to 100.
### `!location safe <name>`
Flag the location as a safe zone.  The bot will automatically kill zombies in the location if players are in it.
To prevent this feature spamming the server it is triggered every 30 seconds. When there are more than 10 players it changes to every minute.
### `!location unsafe <name>`
The bot will no longer kill zombies in the location.
### `!location <name> minigame <game type>`
Flag the location as part of a minigame such as capture the flag.  The minigame is an unfinished idea so this command doesn't do much yet.
### `!location <name> cost <number>`
Require the player to have <number> rTrBucks to teleport there.  The rTrBucks are removed from the player afterwards.

# Location In-Game Only:

***

### `!protect location`
Tell the bot to protect the location that you are in. It will instruct you what to do and will tell you when the location is protected.
### `!unprotect location <optional name>`
Remove bot protection from the location. You can leave out the location name if you are in the location.
### `!location add <name>`
Create a location where you are standing.  Unless you add random spawns, any player teleporting to the location will arrive at your current position.  If you are not on the ground, make sure the players can survive the landing.
### `!location move <name>`
Move an existing location to where you are standing.  Unless you add random spawns, any player teleporting to the location will arrive at your current position.
If you are not on the ground, make sure the players can survive the landing.  If there are existing random spawns for the location, moving it will not move them.
You should clear them and redo them using !location <name> clear and !location <name> random.
### `!locations`
List the locations and basic info about them.
### `!location <name> ends here`
Set the size of the location as the difference between your position and the centre of the location. Handy for setting it visually.
### `!location <name> random`
Start setting random spawn points for the location.  The bot uses your position which it samples every 3 seconds or so.  It only records a new coordinate when you have moved more than 2 metres from the last recorded spot.
Unless you intend players to fall, do not fly or clip through objects while recording.  To stop recording just type stop.
You can record random spawns anywhere and more than once but remember to type stop after each recording or the bot will continue recording your movement and making spawn points from them.
The spawns do not have to be inside the location and you can make groups of spawns anywhere in the world for the location.
### `!set tp <optional location>`
Create a single random teleport for the location you are in or if you are recording random teleports, it will set for that location.
If you provide a location name you will create 1 random TP for that location where you are standing.
### `!location <name>`
See detailed information about a location including a list of players currently in it.
### `!show locations`
When you enter and leave a location you will see a private message informing you of this.
### `!hide locations`
The bot will say nothing when you enter or leave a location except for pvp and pve zone changes.