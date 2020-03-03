# Welcome to the HardcoreParkour wiki!

## [Explore the commands on the command reference page](https://github.com/SondreKindem/HardcoreParkour/wiki/Command-reference)

## Tutorial

1. Create a parkour course (duh).
2. Stand on the block where you want the spawn for the course to be. Run `/hcp create <name>`
3. Now for each checkpoint you want, stand in the center of the area you want you checkpoint, and run `/hcp addcheckpoint <course> [radius] [height]` Height and radius are optional, defaulting to a value of 1.
4. Repeat for each checkpoint. The final checkpoint acts as the goal.
5. Set the kill-height. If players move below this height, they will respawn to the latest checkpoint. Position yourself at the height you want, and use `/hcp setkillheight`. You can specify the height manually if you really want to as well.

Done! Now players can join with `/hcp join <course>`, or create races on your new course. 

### Protips:
* The direction you face when creating a course and adding checkpoints is the direction players will look when respawning!
* If you add or remove checkpoints to an existing course, you should run `/hcp resethighscore <course>`
* Remember to make sure players can't grief your course!
* Mark your checkpoints with colored blocks!