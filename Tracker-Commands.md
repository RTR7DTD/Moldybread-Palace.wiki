# Tracker Commands:

***

### `!track <player> session <number> (session is optional and defaults to the latest)`
### `!next (track the next session)`
### `!last (track the previous session)`
Track the movements of a player.  If a session is given, you will track their movements from that session.
### `!skip <number>`
Skip `<number>` of steps.  Instead of tracking each recorded step, you will skip <number> steps for faster but less precise tracking.
### `!speed <number>`
The default pause between each tracked step is 3 seconds. Change it to any number of seconds from 1 to whatever.
### `!jump <number>`
Jump forward <number> steps or backwards if given a negative number.
### `!goto start`
Move to the start of the current track.
### `!goto end`
Move to the end of the current track.
### `!stop`
Stop tracking.  Resume it with `!go`
### `!go`
Resume tracking.
### `!stop tracking`
Stops tracking and clears the tracking data from memory.  This happens when you exit the server anyway so you don't have to do this.