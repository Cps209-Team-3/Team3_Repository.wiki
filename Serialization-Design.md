# Serialization Design
The file that contains all the information will be called GameBackup.txt.  
Each line of the file will contain a GameObject, but the first line will definitely be information for the world. After that, the objects will be serialized in order of their original creation. Below is what will be in each position after the GameObject has been serialized.

---

* World,Width,Height,Difficulty,Score,CurrentWave,Floor,
* Wall,Image,Position,Direction,Height,Width,
* PlayerTank,Image,Position,Direction,Height,Width,Health,Speed,TurretDirection,
* EnemyTank,Image,Position,Direction,Height,Width,Health,Speed,TurretDirection,State
* Bullet,Image,Position,Direction,Height,Width,Speed,DamageAmount,Type,

---

[World Class](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Tank_Game/src/main/java/model/World.java)  
[Unit Tests](https://github.com/Cps209-Team-3/Team3_Repository/blob/master/Tank_Game/src/test/java/model/WorldTest.java)

Christopher David Disler 11 April 2020