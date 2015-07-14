## Game Design
### Objective
The purpose of this game is to expand the knowledge of early elementary school aged children in chemistry and interest them in STEM related subjects.

### Gameplay Mechanics
This game is a single player, level based game. In order to complete a level, the user must move a physics based beaker around the lab table to collect the falling molecules.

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
### Week 3
* (Completed) Get beaker to move back and forth with restrictions in y axis
* (Completed) Implement "invisible" physics node in beaker
  
### Week 4
* Create molecule class 
* Figure out how to change scientist depending on level
* Make playable model of Level 1
* Ensure core mechanic feels good

### Week 5
* Figure out how to make molecules different colors
* Add more levels
* End of level scene, achievement result 
* Polish
  * Random scientists and random colors 
  * Molecule Particles

### Week 6
* Implement greater difficulty on later levels (different beaker/flask sizes, molecules to avoid, etc)
* Finish making all levels
* Polish
  * More detailed molecules

### Week 7
* Polish
  * Use final artwork
  * More Particle effects

### Week 8
* Screenshots
* Write game description for App store
* Ship to App store
* Promotion