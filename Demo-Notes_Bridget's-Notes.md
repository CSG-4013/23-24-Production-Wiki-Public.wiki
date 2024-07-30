### Notes taken during 3/14 playtest
## Development  
- Stop everything for ear grow animation (it is happening while falling and is overrun by the in air animation). It should play upon landing
- ~Adjust nav mesh to stop flotation~  
```It is a little better now but we are forced to choose between floating above ground and clipping into ground.```
- ~Minimap shape change to circular to reduce weird clipping~
```Duplicate bug```
- ~Mushrooms need 360 vision~  
```Fixed on Panic V2```
- ~Disable melee in dialogue~  
```Duplicate bug```
- Make sure what William presented about the narrative line comes through in the introductory scene
- ~Add counters to all quest collectables in inventory~
- Reduce the size of the counters of items in inventory and change color to hex dfdcc5. RGB is R 223 G 220 B 197 and the opacity should be 255.
- Fix button flicker in dialogue
- ~Chamomile rabbit should not hold flowers, maybe a teacup and change dialogue~  
```The rabbit held the flower so that the player knew what they are looking for. We can swap it out if desired``` 
- Should rabbits with open quests turn to the player upon approach?
- ~Add colliders to rabbits (moot as the models will change)~
- ~It is unclear which apple tree to interact with after speaking to the rabbit. Player would like to interact with any apples and be able to collect more.~ 
- Need a zone for the hopstacle timer?
- ~Need a progress bar for mushroom quest~
- ~The apples do not leave inventory when we give them Oskar~  
` Fixed on Panic V2`  
- ~the doll is staying in inventory after quest is completed~  
` fixed on Panic V2`
- Hopstacle isn't working right  
```Need more details about this```
- lilypads and cattails are gone from spring unstable
- ~there are no enemies~  
```Quest must be started before enemies appear. We opted for no passive enemies```
- ~Usagi needs to change locations and then the feathered friends line needs to begin. And you should get a stick after you finish the quest~  
```Fixed on Panic V2```  

## Design  
- ~look at rabbit village~
   - ~two story house roof clipping~
   - ~fence posts floating~
- ~Fix artifacts on player shirt texture~
- ~Replace Axe with Low Poly and more primitive axe~
- Look at discord for Akram's pst about terrain texture tiling
- ~Player can get caught in between house and hay bails~
- ~Fix weird collider where could get under trees~ 
   - <img width="250" alt="FAC13E2E-266A-42B1-B7CC-18A6FF5BCEBB" src="https://github.com/CSG-4013/23-24-Production/assets/106645400/6d574b12-fb55-47c6-9301-6e4695a8d697">  
- ~Forest colliders are abrupt, add additional smaller colliders for better shape~
- ~Add cattails and lilypads~
- ~Dialogue on hopstacle course needs to direct the player more...Player was totally lost on what to do even once inside the course.~ (I added signs for direction and this may be enough, we need another virgin playtester to confirm it though)
- ~Add signage that is manipulable (Post and rotatable arrow)~
- ~Add fish swimming in water?~  
```(O-O)```  
- ~Remake boundary wall images~
- Grass is overly big...if it is this big, can we make it part when the player walks through it?  
```If there is an animation yes```
- ~Add collider to transporter~  
```Fixed on Panic V2```  
## Narrative  
- ~Check sibblings dialogue to make sure the correct rabbit is talking~
- tutorial exit blocking dialogue - if yes, turn off all tutorial dialogue
> translation: There should be dialogue that prevents the player from leaving the tutorial area. If they choose to skip, complete the quest. if they don't, keep them in the cutscene. 
## Combination
- Intro Cutscene
   - Add new camera angles in intro cutscene
   - Add Particle System/Glow for oracle in cutscene
   - Add jump
