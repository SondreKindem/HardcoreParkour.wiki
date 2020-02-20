# Command reference!
### A list of all commands and what they do

* [Course creation & management](https://github.com/SondreKindem/HardcoreParkour/wiki/Command-reference/_edit#course-creation--management)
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


## /hcp addcheckpoint
Adds a checkpoint to a course.

**Usage:** `/hcp addcheckpoint [name] <Optional: [radius] [height]>`

**Alternative:** `/hcp addcheckpoint [name] [xRadius] [zRadius] [height]`


## /hcp setkillheight
Sets the height at which players should respawn - i.e. if players falls below this height they will respawn at their latest checkpoint. If no height is given, it uses the current height of the user who ran the command.

**Usage:** `/hcp setkillheight [course] <Optional: [height]>`

***

# Player commands

## /hcp info
Returns information about a course.

**Usage:** `/hcp info [name]`


## /hcp join
Joins a course for casual play.

**Usage:** `/hcp join [course]`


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