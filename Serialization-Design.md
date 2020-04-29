# Serialization Design
The file that contains all the information will be called GameBackup.txt (but for tests used GameLoad.txt and GameSave.txt).
Each line of the file will contain the information for exactly one GameObject. The first line of the file will contain the name of the game, followed by the information for the world and will be structured as seen below, with the values of each World variable in the position allotted. Each line following that will contain a GameObject. Each GameObject will be different and will follow the order of their creation into the World. Below is what will be in each position of each GameObject line. The first position will contain the name of the object, followed by all of the information from its variables.

---
* ##,GameName
* World,Width,Height,Difficulty,Score,CurrentWave,CheatMode,WaveScore,
* Wall,ImageName,PositionX,PositionY,Direction,Height,Width
* PlayerTank,ImageName,PositionX,PositionY,Direction,Height,Width,Health,Speed,TurretDirection,ReloadTime,ReloadStatus
* EnemyTank,ImageName,PositionX,PositionY,Direction,Height,Width,Health,Speed,TurretDirection,State,ReloadTime,ReloadStatus
* Bullet,ImageName,PositionX,PositionY,Direction,Height,Width,Speed,DamageAmount,Type
* Powerup,ImageName,PositionX,PositionY,Direction,Height,Width,PowerupType
---

[World Class](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Tank_Game/src/main/java/model/World.java)  
[Unit Tests](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Tank_Game/src/test/java/model/WorldTest.java)  
[GameSave File](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Tank_Game/GameSave.txt)  
[GameLoad File](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Tank_Game/GameLoad.txt) 

Christopher David Disler 11 April 2020