# Command reference!
### A list of all commands and what they do

* [Course creation & management](https://github.com/SondreKindem/HardcoreParkour/wiki/Command-reference/_edit#course-creation--management)
* [Race commands](https://github.com/SondreKindem/HardcoreParkour/wiki/Command-reference/_edit#race-commands)
* [Player commands](https://github.com/SondreKindem/HardcoreParkour/wiki/Command-reference/_edit#player-commands)
* [Misc commands](https://github.com/SondreKindem/HardcoreParkour/wiki/Command-reference/_edit#misc-commands)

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

# Race commands

## /hcp race create
Create a new race session. Must have a unique name. Multiple race sessions can therefore be active on one course.

**Usage:** `/hcp race create [name] [course] <Optional: [time-limit]>`


## /hcp race start
Start a race. Optionally include a countdown, which will also trigger an announcement of the race.
Can only be run by the creator of the race, or server op.

**Usage:** `/hcp race start [name] <Optional: [countdown]>`


## /hcp race end
End the race session. This will announce the standings, and the winner will be the player who either finished first or reached the furthest checkpoint.
Can only be run by the creator of the race, or server op.

**Usage:** `/hcp race end [name]`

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