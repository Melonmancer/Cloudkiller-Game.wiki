_This page contains information on the use of certain prefabs and scripts in the project, and is intended to help with developing new game content. For additional questions or information, contact tech lead Charles, producer Jen for UI info, or art lead Jay for animation info._

## **Patrol Points**
**Small Angel Patrol Points**<br>
Small angels and snitches use the Small Angel Patrol Point to navigate around. These points allow you to set up designated points for an angel to pathfind to, in a set sequence. They also allow you to determine where an angel should look at, and how long they should wait, upon reaching a patrol point. <br>
_Setting up Small Angel Patrol Points_<br>
Add any number of PatrolPoint prefabs (under Prefabs>Angels) to the scene. Make sure they are all positioned on top of the same navmesh. Each patrol point in a patrol must be linked to the same angel spawner (only angels created by that spawner will follow the patrol). Each patrol point must be manually linked to the next patrol point in the sequence by dragging and dropping the next point into the 'Next Patrol Point' field. You can also adjust the wait time for each point. Optionally, you can add a 'look at' point. Create an empty object and position it where you want the angel to look, then drag that into the 'Next Look At Object' field. When the angel reaches the next point in the patrol, it will look at the next 'look at object' listed here. Finally, make sure that one of the patrol points is in the same spot as the angel spawner, and set that point to 'Starts Active'. The angels from that spawner will appear on the point and follow the set patrol.

**Patrol Nodes**<br>
Moving platforms, the Seraphim and its spotlight all use a slightly different 'Patrol Node' to path around. These are simpler than small angel patrol points, but offer less customization.<br>
_Setting up Patrol Nodes_<br>
Create an empty object to serve as the node patrol path. Create any number of child objects, and add a patrol node script to each one. Link the patrol nodes in the desired sequence, and move each node to the spot you want the entity to move to. You can also set the speed and wait time from each node, but this only affects moving platforms. The Seraphim and its spotlight will not use these variables. <br>
_Linking to objects_<br>
Once a patrol path is set, it must be linked up to the entity in question. <br>
For a moving platform, add your parent 'node patrol path' object into the moving platform prefab's 'Node Path' field in the moving platform script.
For the Seraphim or its spotlight, you must use a Seraphim checkpoint to set new patrols. See below for information on setting up a Seraphim checkpoint. <br>

## Respawn Points
Respawn points allow the player to save progress in the level and reappear midway through on death. Use the respawn point prefab to set up a new respawn. It has two parts, the collider and the point. The point is the position the player respawns at. The collider activates the respawn point when the player touches it. You can move these two independently of each other. <br>
KNOWN BUG: The respawn system does not properly account for the absence of certain enemies in a level. If you are making a new scene and running into error messages when the player dies, make sure the scene contains empty objects tagged 'BigAngelSpawner' 'SmallAngelSpawner' and 'SnitchAngelSpawner'. Working on a fix for this.

## Angel Spawners
Angel spawners create new angels in the scene, and allow angels to be reset when the player is killed. Angel prefabs should never be directly added to a scene, as these angels will encounter errors pathfinding, and won't reset when the player dies. Instead, add angel spawners. The SmallAngelSpawner and SnitchAngelSpawner prefab work out of the box, but all the values inside can be further modified to alter the statistics of the spawned angels. For angels to properly navigate, you must also bake a navigation mesh for the scene. Details on how to do this can be found online.<br>
Small Angels chase the player around, and kill them by attacking. <br>
Snitch Angels alert the scene's Seraphim when they detect the player, sending it into pursuit mode. <br>
Note: The snitch angel is designed to work with the Seraphim, and may throw error messages if added to a level that does not contain a Seraphim. <br>

## The Seraphim
The Seraphim 