# Tank Attack Arena Game Specification

### Objects

The Player has control of a single tank in the arena. This tank can move about the arena and fire its cannon at the enemy tanks. Unfortunately, the Player tank can only be shot one time before being destroyed.

Player tank behavior explained in detail in Game Controls section.

![Player Tank](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Game%20Images%20and%20Sprites/greentankv1wider.gif)

Enemy tanks will travel throughout the arena based on the state they are in. They have three states: Charge, Flee, and Pause. The enemies will be firing at the Player tank in all states. In Charge, the enemies will move towards the Player tank. In Flee, the enemies will move away from the Player tank. In Pause, they will not move but still fire at the Player tank. The movement restriction for the enemy tanks is the same as the Player tank's motion controls, found in the Game Controls section. Standard tanks move at a normal speed and have 2 hit points. Heavy tanks are slow and have 4 hit points. Drones orbit the Player tank at fast speeds and have one hit point.

![Enemy Tank](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Game%20Images%20and%20Sprites/bluetankv1wider.gif)
![Heavy Tank](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Tank_Game/src/main/resources/Images/heavytank.gif)
![Drone](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Tank_Game/src/main/resources/Images/drone.gif)

Walls will be used to design the arena layout for each level. They will be placed in specific locations determined by which level the Player is currently playing in.

![Wall](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Game%20Images%20and%20Sprites/wall.png)

Bullets are the things that destroy the tanks. When a bullet is fired from a tank and comes in contact with another tank, the receiving tank is destroyed.

![Projectile](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Game%20Images%20and%20Sprites/projectile.png)

![Explosion](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Game%20Images%20and%20Sprites/explosion.gif)

### Game Play

In Tank Attack Arena, the player has control of a tank with a functional rotating cannon. The objective is to survive as many waves of enemy tanks as possible. The waves won't stop until your tank is destroyed. You earn points by defeating enemies and completing a wave. In order to defeat the enemy tanks, you need to maneuver the arena, aim your cannon at them, and fire. If your bullet comes in contact with an enemy, the enemy will lose health. The game ends once the player's tank has been destroyed, which takes a various number of hits dependant on the difficulty selected.

### Game Controls

The player will control their tank using the WASD keys and their mouse. WASD will control the direction and movement of the tank itself. The tank will be restricted to moving forwards and backwards and rotating slowly left and right. The mouse will be used to aim the tank's cannon across the arena and to fire the cannon.

* W: Move forward in the direction the tank is pointing
* S: Move backward from the direction the tank is pointing
* A: Rotate left (counter-clockwise)
* D: Rotate right (clockwise)
* Mouse: Cannon aims towards where the cursor is positioned on the game screen
* Left-Click: Cannon fires a bullet towards the postition of the cursor at the time it was clicked
* Firing animation: ![Cannon Firing](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Game%20Images%20and%20Sprites/cannonfiresprites.gif)

### Difficulty

There will be three difficulties to choose from after selecting "New Game" on the title screen: Easy, Medium, and Hard. Each difficulty will feature less health for the player tank and a certain arena layout. Arena Layout explained below.

### Level Design

The separate level designs are determined by what difficulty is chosen before the game starts. For easy, there will be a simple layout of barriers in the arena that is easily navigable. Medium has less cover for the Player to use, and Hard has no cover at all. Enemy tanks will spawn in different locations in each level, as well.

This will be the starting background for each level:

![Map](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Game%20Images%20and%20Sprites/map.png)

### Scoring

Each time you defeat an enemy tank, you gain points. Once an entire wave has been completed, you will gain bonus points based on the number of enemies defeated in that wave.

* Tank - 25 points
* Wave completed - 50% of points gained in that wave added on top of the points gained that wave

Total points increases with every tank defeated when it is defeated. The wave bonus is added only if a wave is completed.

Process: Total points + tank defeated (25). After wave completed: tanks defeated in the wave times the wave bonus ((# of tanks * 25) * .5) + Total points.

### Cheat Mode

The Cheat Mode for this game will simply not allow the Player tank to die. All bullets from enemy tanks will not destroy the Player's tank.

### Title Screen

The Title Screen will feature six buttons: New Game, Load Game, Help, About, High Scores, and Exit. The New Game button will display a new screen that allows the player to choose which difficulty they desire to play. After choosing their difficulty, it will show another screen that allows the user to customize the tank they will use. After customization, they will have to press the Start button found at the top of the screen which will start the game. The Load Game button will resume the game that was previously being played that had not been finished. The Help button will open the Help Screen, the About button will open the About Screen, and the High Scores button will open the High Scores Screen. Exit will close the window. Each screen, except the Title Screen, will have a Back button that will display the screen previously shown.

### Help Screen

The Help Screen will have explanations for player tank controls, enemy tank behavior, power-ups, and scoring. There will be slides dedicated to each section with word explanations along with visual aid. Buttons found to the left and right of the slides can be used to move between the slides.

### About Screen

The About Screen will list the developers who made the game and credit SFX and music sources.

### High Score Screen

The High Score Screen will display the highest scores earned from highest to lowest sorted by difficulty played.

### Technical Description

This game will function on a Windows platform.

### Sound Effects to be Included

[Firing and Reloading sounds](https://gamesounds.xyz/?dir=Sonniss.com%20-%20GDC%202016%20-%20Game%20Audio%20Bundle/SoundMorph%20-%20Future%20Weapons%202)

[More Firing and Reloading](https://gamesounds.xyz/?dir=Sonniss.com%20-%20GDC%202018%20-%20Game%20Audio%20Bundle/SoundMorph%20-%20FUTURE%20WEAPONS%203)

[Ambience Wind background (second selection shown in link)](https://gamesounds.xyz/?dir=Sonniss.com%20-%20Game%20Audio%20Monthly%20-%206/Bluezone%20-%20%20Abandoned%20Labs%20Dark%20Cinematic%20Samples)

Credit: [GameSounds.xyz](https://gamesounds.xyz/)

### Music

[Background Music](https://incompetech.filmmusic.io/song/3765-floating-cities)