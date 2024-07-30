User Interface:

  Options Menu:
  * ~needs to be scrollable with mouse wheel~
  * Missing ‘J’ for journal in the keymap options in pause menu
```I'm working on this ~CW```
  * ~‘ESC’ key to exit options menu (or any other system)~
  * Key rebinding not working.
```I'm working on this ~CW```

  Journal:
  * Should be able to select the quest you want to track.  
```Need to fix journal button UI hitboxes```
  * ~Journal name is cut off at top~
  * ~Journal/Quest log shows completed quests?~

  MAP:
  * Quest locations or general areas should show on map - Specifically where is the valley for flower picking? What general area is the bird's nest? etc.  
  * ~Rabbit icons too big?~
  * ~Can’t scroll to side of map~  
```Duplicate bug. Will be fixed when player rotation is fixed```
  * ~Icon rotations, should always be up?~
  * ~NPC ‘Sach’ does not have a icon~  
```Not sure who Sach is```

  Other:
  * ~Inventory needs to say ‘Inventory’~
  * ~Inventory icons need updating.~ Will be fixed by Ava's PR 
  * ~Consistent fonts on all dialogues, interfaces, icons, etc. (Tully Quest, NPC Names)~  
` Krieger is fixing this `
  * ~Enter or Space bar should work on any dialogue boxes in place of clicking on continue or next.~
  * ~‘ESC’ key to exit any menu or dialogue (including Options menu)~
  * ~Tutorial dialog boxes should be consistent with all other dialog boxes in game.~


Save Game Functionality

Game play
* Missing introduction on character. Wake up in ruins? Grew from ground? Fell from sky?
* ~~Player can walk through NPCs?~~    
`They were missing colliders, Bridget fixed this`
* Missing day night cycle with lanterns and house lights  
```Correct```  
* ~Skybox clouds need updating with student art. Needs night sky version. Miasima version for final level?~
* ~~Tutorial area the ball keeps rolling forever.~~
* ~Refine axe swing animation~
* LOD on terrain?  
```Yes```
* Camera movement is jumpy
* Set camera to not clip trees. Possibly change trees (or other objects) that come between player and camera into X-ray mode.
* Leg click/snap on player run animation
* ~Health bar on enemy (mushrooms) should always face player (X, Y, and Z rotation)~
* ~Rabbits are floating above terrain~  
```Duplicate Bug. Should be better, but had to choose between above ground or clipping into ground```
* Oracle Quest: Oscar Jump: The dialogue switched between calling the player a "blank slate" to "blank canvas". Stick to "blank slate" term in all dialogue.  
* ~Enemy attacks don’t always damage player?~  
```They have bad aim```
* ~Axe is swinging during dialogue.~  
```Duplicate bug```
* Player death wake up should occur in a house.
* ~Apple quest only works on one tree? Change to all trees, OR make a reason that its only this tree. (golden apples, ripe apples, special apples, etc). Highlight apples with outline.~  
```Fixed with Krieger's dialogue changes```
* ~~You can swim through the dock.~~
* Prevent camera from showing view under water.
* ~~Nest object does not have ‘Nest’ description like other objects~~
* Can’t talk to the NPC ‘Deroc’... Now named 'Sheila' ??