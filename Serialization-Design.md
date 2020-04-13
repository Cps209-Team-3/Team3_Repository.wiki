# Serialization Design
The file that contains all the information will be called GameBackup.txt.  
The first line will contain the information for the world and will be structured as seen below, with the values of each variable in the position allotted. Each line following that will contain a GameObject. The order will correspond with the order of the GameObjects list in the World class. Below is what will be in each position of each GameObject, the first position will contain the name of the object, followed by all of the information from its variables.

---

* World,Width,Height,Difficulty,Score,CurrentWave,FloorLocation,
* Wall,ImageLocation,PositionX,PositionY,Direction,Height,Width,
* PlayerTank,ImageLocation,PositionX,PositionY,Direction,Height,Width,Health,Speed,TurretDirection,
* EnemyTank,ImageLocation,PositionX,PositionY,Direction,Height,Width,Health,Speed,TurretDirection,State
* Bullet,ImageLocation,PositionX,PositionY,Direction,Height,Width,Speed,DamageAmount,Type,

---

[World Class](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Tank_Game/src/main/java/model/World.java)  
[Unit Tests](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Tank_Game/src/test/java/model/WorldTest.java)

Christopher David Disler 11 April 2020