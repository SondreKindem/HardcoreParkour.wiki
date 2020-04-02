# Command reference!
### A list of all commands and what they do

* [Player commands](https://github.com/SondreKindem/HardcoreParkour/wiki/Command-reference#player-commands)
* [Race commands](https://github.com/SondreKindem/HardcoreParkour/wiki/Command-reference#race-commands)
* [Course creation & management](https://github.com/SondreKindem/HardcoreParkour/wiki/Command-reference#course-creation--management)
* [Admin commands](https://github.com/SondreKindem/HardcoreParkour/wiki/Command-reference#admin-commands)
* [Config commands](https://github.com/SondreKindem/HardcoreParkour/wiki/Command-reference#config-commands)

***

# Player commands

## /hcp join
Joins a course for casual play.

**Usage:** `/hcp join [course-name]`
<br>**Perm:** `hcp.player`


## /hcp leave
Lets player leave the current course or race.

**Usage:** `/hcp leave`
<br>**Perm:** `hcp.player`


## /hcp help
Quick tutorial on basic commands for players.

**Usage:** `/hcp help`
<br>**Perm:** `hcp.player`


## /hcp usage
Gives a list of all available commands.

**Usage:** `/hcp usage`


## /hcp info
Returns information about a course.

**Usage:** `/hcp info [course-name]`
<br>**Perm:** `hcp.player`


## /hcp list
Returns a list of all courses.

**Usage:** `/hcp list`
**Alias:** `/hcp courses`
<br>**Perm:** `hcp.player`


## /hcp races
Returns a list of all active races.

**Usage:** `/hcp races`
**Alias:** `/hcp race list`
<br>**Perm:** `hcp.player`


## /hcp respawn
Lets the player respawn at their checkpoint.

**Usage:** `/hcp respawn`
<br>**Perm:** `hcp.player`


## /hcp restart
Lets the player restart the course.

**Usage:** `/hcp restart`
<br>**Perm:** `hcp.player`

***


# Race commands

## /hcp race join
Joins an active race.

**Usage:** `/hcp race join [race]`
<br>**Perm:** `hcp.race.player`


## /hcp race create
Create a new race session. Multiple race sessions can be active on one course, but there can only be one race session per user.

**Usage:** `/hcp race create [course-name] <Optional: [time-limit]>`
<br>**Perm:** `hcp.race.create`


## /hcp race start
Start a race. Only works if the player has a race session. Optionally include a countdown, which will also trigger an announcement of the race.
Can only be run by the creator of the race.

**Usage:** `/hcp race start <Optional: [countdown]>`
<br>**Perm:** `hcp.race.create`


## /hcp race end
End the race session. This will announce the standings, and the winner will be the player who either finished first or reached the furthest checkpoint.
Can only be run by the creator of the race.

**Usage:** `/hcp race end`
<br>**Perm:** `hcp.race.create`


## /hcp challenge
Challenge a player to a race

**Usage:** `/hcp challenge [player]`
<br>**Perm:** `hcp.challenge`


## /hcp accept
Accept a race challenge

**Usage:** `/hcp accept`
<br>**Perm:** `hcp.challenge`

***


# Course creation & management

## /hcp create
Create a new parkour course.

**Usage:** `/hcp create [course-name]`
<br>**Perm:** `hcp.admin`


## /hcp remove
Remove a course.

**Usage:** `/hcp remove [course-name]`
**Alias:** `/hcp delete [course-name]`
<br>**Perm:** `hcp.admin`


## /hcp addcheckpoint
Adds a checkpoint to a course. Note that if you want to supply one optional value, you must supply both. Default for both optionals are 1.

The final checkpoint counts as the goal.

**Usage:** `/hcp addcheckpoint [course-name] <Optional: [radius] [height]>`
<br>**Perm:** `hcp.admin`


## /hcp setrespawnheight
Sets the height at which players should respawn - i.e. if players falls below this height they will respawn at their latest checkpoint. If no height is given, it uses the current height of the user who ran the command.

If respawnheight is never set, the default value of 0 is used - so players will have to fall into the void to respawn.

**Usage:** `/hcp setrespawnheight [course-name] <Optional: [height]>`
**Alias:** `setkillheight`
<br>**Perm:** `hcp.admin`


## /hcp clearcheckpoints
Did you mess up your checkpoints, or you want to move them? This command removes all checkpoints from a course.

**Usage:** `/hcp clearcheckpoints [course-name]`
<br>**Perm:** `hcp.admin`

## /hcp replacestart
Moves the course start location to your current location. Use this together with clearcheckpoints to move a course without deleting course stats.

**Usage:** `/hcp replacestart [course-name]`
<br>**Perm:** `hcp.admin`

***


# Admin commands

## /hcp close
Closes the course, booting all players from it and preventing anyone from joining it.

**Usage:** `/hcp close[course-name]`
<br>**Perm:** `hcp.admin`


## /hcp open
Allows players to join the course again.

**Usage:** `/hcp open[course-name]`
<br>**Perm:** `hcp.admin`


## /hcp goto
Teleport to a course.

**Usage:** `/hcp goto [course-name]`
<br>**Perm:** `hcp.admin`


## /hcp gotocheckpoint
Teleport to a checkpoint in a course.

**Usage:** `/hcp gotocheckpoint [course-name] [checkpoint-number]`
<br>**Perm:** `hcp.admin`


## /hcp race forcestart
Force start a race. Optionally include a countdown, which will also trigger an announcement of the race.

**Usage:** `/hcp race forcestart [name] <Optional: [countdown]>`
<br>**Perm:** `hcp.admin`


## /hcp race forceend
Force end the race session. This will announce the standings, and the winner will be the player who either finished first or reached the furthest checkpoint.

**Usage:** `/hcp race forceend [name]`
<br>**Perm:** `hcp.admin`


## /hcp resethighscore
Removes the fastest time and player stats from a course. Useful for when you modify the course.

**Usage:** `/hcp resethighscore [course-name]`
<br>**Perm:** `hcp.admin`

***


# Config commands

## /hcp config broadcastRaceFinish
Will the plugin broadcast the position a player finished in whenever a player finishes a race?

**Usage:** `/hcp config broadcastRaceFinish [true|false]`
<br>**Perm:** `hcp.admin`


## /hcp config spectateAfterRace
Will players who finish a race spectate the rest of the race?

**Usage:** `/hcp config spectateAfterRace [true|false]`
<br>**Perm:** `hcp.admin`


## /hcp config playerGhosts
Make players in courses transparent?

**Usage:** `/hcp config playerGhosts [true|false]`
<br>**Perm:** `hcp.admin`

***