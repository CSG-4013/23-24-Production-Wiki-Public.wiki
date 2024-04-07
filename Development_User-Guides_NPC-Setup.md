## Basic NPC prefab setup
This will walk through the basic setup for an NPC
1. Create a new empty object named appropriately to act as the root object for the NPC
1. Zero out the transform, rotation, and set scale to 1,1,1
   - Do this for almost every object
1. Create a prefab from the root object in the appropriate Prefabs -> Characters folder
1. Open the newly created NPC prefab
1. Create an empty child-object named "Geometry"
   - Ensure Geometry is also zeroed out!
1. Attach model as child of new Geometry object
   - Setup up animator as needed
1. Add a map icon prefab to the root object

## Basic NPC Interaction setup
If you want the NPC to talk with the player
1. Add a new NPC Interaction prefab to the character
1. Move the NPC Interaction to where you want the player to look
1. Follow [Basic Setup](https://github.com/CSG-4013/23-24-Production/wiki/Development_User-Guides_Dialogue-System#basic-setup) to create the NPC's dialogue

## Example
![image](https://github.com/CSG-4013/23-24-Production/assets/56270795/971264e7-ad38-4c99-bbf1-0f978bc0765f)

