* GOAL: Display dungeon in 2D and 3D view based von procedural generated dungeons
  * [Procedural Generation in Godot - Part 1: Mazes · KCC Blog (kidscancode.org)](https://kidscancode.org/blog/2018/08/godot3_procgen1/)
  * [Playlist](https://www.youtube.com/playlist?list=PLsk-HSGFjnaH82Bn6xbQNehatj3sIvtMQ)
  * [First video](https://www.youtube.com/watch?v=YShYWaGF3Nc&list=PLsk-HSGFjnaH82Bn6xbQNehatj3sIvtMQ)
* 3D View (FirstPersonView)
  * add strafe_left, strafe_right
  * Add door assets to create rooms with doors
  * remove unnecessary code and assets
* 2D View (TopDownView)
  * Add facing to player
* FirstPersonView and Player3D check if wall (String) has wall. Create an object which contains wall (String), hex (int) and has_wall. Use also constants for walls (const North_Wall = 0b0001)
  * Create DungeonMap class
* Create better TileSets with proper tileIds (0-f)
