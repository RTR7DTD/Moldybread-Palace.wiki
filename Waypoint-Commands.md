# Waypoint Commands:

***

### `!set waypoints public/restricted`
Make waypoints accessible to all (except new players) or restricted to donors only.
### `!set max waypoints <number>`
### `!set max waypoints <player> number <number>`
### `!set max waypoints donors <number>`
Set the max number of waypoints players can have or a specific player can have.
### `!set waypoint cost <number>`
Set a price to use waypoints.  Players must have sufficient rTrBucks to teleport.
### `!set waypoint create cost <number>`
Set a price to create waypoints.  Players must have sufficient rTrBucks
### `!set waypoint cooldown <number>`
Set how long in seconds players must wait between uses of waypoints


# Waypoint Commands (In-Game Only):

***

### `!open waypoint (or wp)`
Share the first waypoint with your friends.  The 2nd waypoint is always private.
### `!close waypoint (or wp)`
Make the first waypoint private again. This is its default state.
### `!set waypoint (or wp or wp1)`
Create or move your first waypoint where you are standing.  It retains its current status.
### `!clear wp <name>`
Delete a named waypoint.  If they are linked, this also unlinks them.
### `!waypoint or !wp1 or !<your name>`
Teleport to your first waypoint.
### `!waypoints <player name>`
List the waypoints of a player.
### `!link wp <name of wp1> to <name of wp2>`
Link your waypoints to create a portal instead.  In this mode you cannot teleport to them, instead you activate them by stepping into them.
### `!unlink waypoints (or !unlink wp)`
Close your portal and convert each end back into two waypoints which you can teleport to as normal.
