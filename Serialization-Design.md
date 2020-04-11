# Serialization Design
Each line of the file will contain a GameObject, but the first line will definitely be information for the world. After that, the objects will be serialized in order of their original creation. Below is what will be in each position after the GameObject has been serialized.

---

* World,Width,Height,Difficulty,Score,CurrentWave,Floor,
* Wall,Image,Position,Direction,Height,Width,
* PlayerTank,Image,Position,Direction,Height,Width,Health,Speed,TurretDirection,
* EnemyTank,Image,Position,Direction,Height,Width,Health,Speed,TurretDirection,State
* Bullet,Image,Position,Direction,Height,Width,Speed,DamageAmount,Type,

