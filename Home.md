## Game Design
### Objective
The purpose of this game is to expand the knowledge of early elementary school aged children in chemistry and interest them in STEM related subjects.

### Gameplay Mechanics
This game is a single player based game. The player will start on the first level. In order to pass the level, the user must catch all of the falling molecules into the beaker provided at the bottom of the screen. 

### Level Design
There will be 20-30 levels in this game. The levels will become more difficult when the molecules have faster speeds and when the molecules have different shooting angles. After Level 15, there will a variety of molecule colors. The user will have to avoid all red molecules and collect all the other molecules in order to win the game.

## Technical
### Scenes
* Main Menu - popup with characters and name of game and play button
* Gameplay scene - scene where the levels are loaded
* Transition scene - scene between levels where the user is informed of what they made and can choose to continue on to the next level
* Level select scene - scene where the user can select which level they want to play
* Pause scene - scene where the user can choose to continue the current level, go to the main menu, or go to level select

### Controls/Input
* Main Menu
  * Play button
* Gameplay
  * Level loads
  * User swipes beaker left and right to catch falling molecules
* Level Select
  * User is able to select which level they want to play
* Pause scene
  * User can select continue, restart, main menu, or level select


### Classes/CCBs
* Scenes
  * Main Menu
  * Gameplay 
  * Level Select
  * Pause/Options 
  * Transition (between levels)
  

* Nodes/Sprites
  * Entity (abstract superclass)
    * Scientist character class
    * Beaker
    * Molecule
    * Particle effect
  * WorldObject (abstract superclass)
   
## MVP Milestones
### Week 1 (7/7 - 7/12/2015)
* Get beaker to move back and forth with restrictions in y axis
  * Implement "invisible" physics node in beaker
  

### Week 2 (7/13 - 7/19/2015) - _finishing a playable build_
* Create molecule class 
  * Figure out how to make molecules and particles different colors
  * Figure out how to change scientist depending on level
  * Make playable model of Level 1
  * Implement more levels

### Week 3 (7/20 - 7/26/2015)
* Finish making all levels
* Finish core transitions 
* Random scientists and random colors 



### Week 4 (7/27 - 8/2/2015) - _finishing core gameplay_
* More detailed molecules
* Different variations of levels 
* Implement greater difficulty on later levels (different beaker/flask sizes, molecules to avoid, etc)


### Week 5 (8/3 - 8/9/2014)
* Finishing touches on art assets
* Particle effects

### Week 6 (8/11 - 8/15/2014) - _finishing the polish_
* Screenshots
* Write game description for App store
* Ship to App store