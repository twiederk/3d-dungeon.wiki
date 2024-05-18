* Create 2D view out of 2D map based on Procedural Generation in Godot - Part 1: Mazes 
  * [Procedural Generation in Godot - Part 1: Mazes · KCC Blog (kidscancode.org)](https://kidscancode.org/blog/2018/08/godot3_procgen1/)
  * [Playlist](https://www.youtube.com/playlist?list=PLsk-HSGFjnaH82Bn6xbQNehatj3sIvtMQ)
  * [First video](https://www.youtube.com/watch?v=YShYWaGF3Nc&list=PLsk-HSGFjnaH82Bn6xbQNehatj3sIvtMQ)
* Create 3D view out of 2D map with 4-Bit based on Heartbeast 3D Dungeon Code Walkthrough
  * [3D Dungeon Code Walkthrough in Under 15 Minutes - Godot 3.4](https://www.youtube.com/watch?v=6yqObNCkiiY&list=PLqd33NMgrBvPP-UtQNysP3WIRP6bgz7fr)
  * add smooth moving
  * remove unnecessary code and assets
  * remove debugger warnings
  * replace binary literals with constants (const North_Wall = 0b0001)
  * Remove Globals.map
* Implement loading of 2D map use tests of [Paper labyrinth](https://www.codingame.com/ide/puzzle/paper-labyrinth)
  * [Paper Labyrinth Notes](https://github.com/twiederk/Coding-Game-Puzzles/blob/master/src/test/resources/PaperLabyrinthNotes.jpg)
  * Implement conversion from wall code (hex) to texture id in atlas (Vector2)
  * place tiles from map on tilemap (see [dinozoo level.gd](https://github.com/twiederk/DinoZoo/blob/main/levels/Level.gd))
* GOAL: Display dungeon in 2D and 3D view based von procedural generated dungeons