# Command reference!
### A list of all commands and what they do

* [Course creation & management](https://github.com/SondreKindem/HardcoreParkour/wiki/Command-reference#course-creation--management)
* [Admin commands](https://github.com/SondreKindem/HardcoreParkour/wiki/Command-reference#admin-commands)
* [Race commands](https://github.com/SondreKindem/HardcoreParkour/wiki/Command-reference#race-commands)
* [Player commands](https://github.com/SondreKindem/HardcoreParkour/wiki/Command-reference#player-commands)
* [Misc commands](https://github.com/SondreKindem/HardcoreParkour/wiki/Command-reference#misc-commands)

***

# Course creation & management

## /hcp create
Create a new parkour course.

**Usage:** `/hcp create [name]`


## /hcp remove
Remove a course.

**Usage:** `/hcp remove [name]`
**Alias:** `/hcp delete [name]`


## /hcp addcheckpoint
Adds a checkpoint to a course. Note that if you want to supply one optional value, you must supply both. Default for both optionals are 1.

The final checkpoint counts as the goal.

**Usage:** `/hcp addcheckpoint [name] <Optional: [radius] [height]>`


## /hcp setkillheight
Sets the height at which players should respawn - i.e. if players falls below this height they will respawn at their latest checkpoint. If no height is given, it uses the current height of the user who ran the command.

If killheight is not set, the default value of 0 is used - so players will have to fall into the void to respawn.

**Usage:** `/hcp setkillheight [course] <Optional: [height]>`

***


# Admin commands

## /hcp goto
Teleport to 

**Usage:** `/hcp goto [course-name]`


## /hcp gotocheckpoint
Teleport to 

**Usage:** `/hcp gotocheckpoint [course-name] [checkpoint-id]`


## /hcp race forcestart
Force start a race. Optionally include a countdown, which will also trigger an announcement of the race.

**Usage:** `/hcp race forcestart [name] <Optional: [countdown]>`


## /hcp race forceend
Force end the race session. This will announce the standings, and the winner will be the player who either finished first or reached the furthest checkpoint.

**Usage:** `/hcp race forceend [name]`

***


# Race commands

## /hcp race create
Create a new race session. Multiple race sessions can be active on one course, but there can only be one race session per user.

**Usage:** `/hcp race create [course] <Optional: [time-limit]>`


## /hcp race start
Start a race. Only works if the player has a race session. Optionally include a countdown, which will also trigger an announcement of the race.
Can only be run by the creator of the race, or server op.

**Usage:** `/hcp race start <Optional: [countdown]>`


## /hcp race end
End the race session. This will announce the standings, and the winner will be the player who either finished first or reached the furthest checkpoint.
Can only be run by the creator of the race, or server op.

**Usage:** `/hcp race end`

***

# Player commands

## /hcp info
Returns information about a course.

**Usage:** `/hcp info [name]`


## /hcp courses
Returns a list of all courses.

**Usage:** `/hcp courses`
**Alias:** `/hcp list`


## /hcp races
Returns a list of all active races.

**Usage:** `/hcp races`
**Alias:** `/hcp race list`


## /hcp join
Joins a course for casual play.

**Usage:** `/hcp join [course]`


## /hcp race join
Joins an active race.

**Usage:** `/hcp race join [race]`


## /hcp leave
Lets player leave the current course or race.

**Usage:** `/hcp leave`


## /hcp respawn
Lets the player respawn at their checkpoint.

**Usage:** `/hcp respawn`


***


# Misc commands

## /hcp goto
Teleport to the start of a course.

**Usage:** `/hcp goto [name]`


## /hcp gotocheckpoint
Teleport to a checkpoint in a course.

**Usage:** `/hcp goto [course-name] [checkpoint-index]`

***