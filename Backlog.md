* GOAL: Display dungeon in 2D and 3D view based von procedural generated dungeons
  * [Procedural Generation in Godot - Part 6: Dungeons](https://kidscancode.org/blog/2018/12/godot3_procgen6/)
  * [Procedural Generation in Godot - Part 1: Mazes · KCC Blog (kidscancode.org)](https://kidscancode.org/blog/2018/08/godot3_procgen1/)
  * [Playlist](https://www.youtube.com/playlist?list=PLsk-HSGFjnaH82Bn6xbQNehatj3sIvtMQ)
  * [First video](https://www.youtube.com/watch?v=YShYWaGF3Nc&list=PLsk-HSGFjnaH82Bn6xbQNehatj3sIvtMQ)
* 3D View (FirstPersonView)
  * add strafe_left, strafe_right
  * Add door assets to create rooms with doors (use layers of tilemap)
* 2D View (TopDownView)
  * Add facing to player
* Create DungeonMap class
  * FirstPersonView and Player3D check if wall (String) has wall.
  * Create an object which contains wall (String), hex (int) and has_wall.
  * Use also constants for walls (const North_Wall = 0b0001)
* Clean up usage and conversion of walls (String) and hex (int) about map. Three Array of string is only for saving or debugging purposes. The Array of ints is the important one to work with.
* Create better TileSets with proper tileIds (0-f)
