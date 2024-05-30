# Goals
* [DONE] Display dungeon in 2D and 3D view, based on procedural generated dungeons
* Create dungeons with rooms based on procedural generated dungeons
  * [Procedural Generation in Godot - Part 6: Dungeons](https://kidscancode.org/blog/2018/12/godot3_procgen6/)
* Display monster in dungeon

# Requirements
* 3D View (FirstPersonView)
  * add strafe_left, strafe_right
  * Add door assets to create rooms with doors (use layers of tilemap)
* 2D View (TopDownView)
  * Add facing to player
* Create DungeonMap class
  * FirstPersonView and Player3D check if wall (String) has wall.
  * Type Arrays: Array[int], Array[String]
  * Create an object which contains wall (String), hex (int) and has_wall.
  * Use also constants for walls (const North_Wall = 0b0001)
* Clean up usage and conversion of walls (String) and hex (int) about map. Three Array of string is only for saving or debugging purposes. The Array of ints is the important one to work with.
* Create better TileSets with proper tileIds (0-f)
* Look for text file containing ideas about projects, which I once wrote
* Create adventure based on my first D&D adventure called Ballista
  * Village is threaten by a dragon
  * They order a ballista
  * The ballista gets capture on the way by a band of orks
  * The players must enter the cave of the orks and get the ballista back
  * The players must enter the lair of the dragon and kill him with the ballista
  * The cave of the orks is in a forest nearby the village
  * In the forest also a witch lives. She can help or block the players depending on their behaviour.