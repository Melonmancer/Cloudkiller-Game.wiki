# Naming Conventions  
Variables should be named using camelCase, and should be named after the information they store.  
Examples:
* speed
* viewDirection
* playerHealth

Functions, Methods and Classes should be named using PascalCase, and should be named after what they do/are.  
Examples:
* ProcessPlayerMovement()
* DisguisePlayer()
* class SmallAngel

Scripts should be named using PascalCase, and should be named after what they do/the code they contain.  
Examples:
* PlayerMovement.cs
* SmallAngel.cs
* CalculateVision.cs

All other objects in the Unity project, such as prefabs and imported assets, should be named using PascalCase as above, and named after the asset they represent.

# Syntax Conventions  
Variables should always be declared at the top of a script (before any functions), or at the top of the function in which it is used.  
Whenever curly brackets are used, the contents inside should be indented and placed on new lines.  
For example:  
_if (playerIsRevealed)  
{  
&nbsp;&nbsp;&nbsp;&nbsp;UndisguisePlayer();  
&nbsp;&nbsp;&nbsp;&nbsp;DamagePlayer(5);  
}_  

# Documentation Conventions  
Comments should be used at the declaration of every function, method and class to describe what it does/contains.  
Comments should be placed directly above the line of code that they are referring to, with at least one empty line preceding them.  
For example:  
_//Creates a new direction based on which keys the player is pressing  
direction = new Vector3(horizontal, 0f, vertical).normalized;_  

_//Moves the player object in the new direction  
playerObject.transform.Translate(direction * speed * Time.deltaTime);_  
  
# File Structure Conventions
All files used in the Unity project should be stored and organised based on the type of asset and their role in the game. Currently, the project's asset folder includes folders for scripts, prefabs, imported meshes, scenes, and so on. These folders break down further into topics, such as the script folder containing folders for 'Angel' scripts, and 'Player' scripts. This mode of organisation will make it easier to find key files and navigate the project without accidentally disturbing the work of other contributors.