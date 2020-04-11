# Serialization Design
Each line of the file will contain a GameObject, but the first line will definitely be information for the world. After that, the objects will be serialized in order of their original creation. Below is what will be in each position after the GameObject has been serialized.

---

* World,Difficulty,Score,CurrentWave,
* Wall,Image,Position,Direction,Height,Width,
* Tank,Image,Position,Direction,Height,Width,Health,Speed,
* Bullet,Image,Position,Direction,Height,Width,Speed,DamageAmount,Type,

