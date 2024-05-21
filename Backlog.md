* GOAL: Display dungeon in 2D and 3D view based von procedural generated dungeons
  * [Procedural Generation in Godot - Part 1: Mazes · KCC Blog (kidscancode.org)](https://kidscancode.org/blog/2018/08/godot3_procgen1/)
  * [Playlist](https://www.youtube.com/playlist?list=PLsk-HSGFjnaH82Bn6xbQNehatj3sIvtMQ)
  * [First video](https://www.youtube.com/watch?v=YShYWaGF3Nc&list=PLsk-HSGFjnaH82Bn6xbQNehatj3sIvtMQ)
* Support larger maps, not only 4x4
* Analyse curren program flow and understand how to restruture
  * Which scene references the map scene as export variable?
* Restructure scenes
  * Extract FirstPersonView from Univers
  * Rename Overview -> TopDownView
  * Display Player in TopDownView
* Create better TileSets with proper tileIds (0-f)
* Remove warning from Git (LF will be replaced by CRLF the next time Git touches it)
* Universe
  * The Universe contains the Overview, which displays 2d map
  * The Universe contains the FirstPersonView, which displays 3d map
  * The Universe contains the Map which contains the tilemap with the dungeon
  * The Universe loads different maps
  * The Universe contains the player which is responsible for movement
* 3D View (FirstPersonView)
  * add smooth moving
  * remove unnecessary code and assets
  * remove debugger warnings
  * replace binary literals with constants (const North_Wall = 0b0001)
  * Remove Globals.map
* 2D View (Overview)
  * Add facing to player
  * Add turn to player
  * Allow to use different maps
  * use in 3D view



