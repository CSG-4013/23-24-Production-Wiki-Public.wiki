# Final Notes - After Semester Build
- ~the bushes on the rock side of the map are awful. Need to consider changing these somehow or removing them. It is too bizarre to run through the massive bushes and having some with colliders and some without is frustratingly inconsistent.~     
- ~menu semi-transparent background overlay isn't big enough (maybe it isn't set to scale?)~
- ~in the beginning, if you go up the mountain and come down by Oskar it triggers his apple dialogue and doesn't not trigger the intro cutscene. if you walk back toward the valley and talk to him again it will trigger it but i think it could be avoided totally which would be VERY BAD. maybe it is a collider box size issue?~
- ~the credits are not centered in the cutscene~
- ~Lyon mentions giving the power-stone which we were supposed to completely cut from being mentioned~
- ~Sheila says "zoom around" when giving you the Ram ability and it sounds like a camera/view thing. consider changing to "sprint around"~
- ~Sheila also says mana, maybe change it to stamina?~
- if you try to play the game again after winning, the zone3 music persists. 
- ~fix mushroom texture to be in line with color palette~   
- ~add a particle system in leu of death animation~  
- ~take out the description of what the oracle and oskar are doing in the opening cut scene now they actually do it?~
- ~jasper needs a collider~
- ~flint still has this weird dialogue on him after he is released--> it is not on flint exactly, it is the interaction with the rock on flint but it isn't going away until you push f but if you do that during flints dialogue it breaks and doesn't come back...it should be destroyed with the breakable rock because the canvas and interactor are children of the breakable rock...  
![image](https://github.com/CSG-4013/23-24-Production/assets/106645400/83a21e5e-83e0-4719-b733-a95d83562412)
![image](https://github.com/CSG-4013/23-24-Production/assets/106645400/16fee09b-b60d-4ebf-8034-7d6d5eebbdac)~  
- ~Can walk through Blanc~  
- ~Change the LOD on flint's rock so that it can be seen from farther away~  
Not Priority:
- the player still controls the character during the eargrow animation  
- suiki begins walking before her animation ends after you return the doll  
- the end sequence of tasks are a bit confusing  
- i got the rocket launcher in the beginning when i did the tutorial and when i went to play with it later it was no longer in my inventory but i don't know exactly when that happened  
- oskar jumping in the begining is weird, consider suprised animation? will need to update controller and layers  
# Notes taken during 4/19 Open House
## Design  
- ~~Shash has a single vertex in foot that is stationary in animation~~  
- Need power stone model  
- Need power stone sprite  
- force stone model  
- force stone sprite  
- ~Get some materials back on creepy rabbits~  
- rock prints look like dinosaur droppings  
- rock people need colliders  
- remake tree boundaries using mini-map images  
- create rig for rabbits to turn and face player upon approach  
- copy rig and look point from player/rabbits for rabbits to look at player
- fill starting valley with chamomile flowers  
- Player's melee needs to mask left arm  
- consider modeling wall, kids thought was also fake (or draw it with better definition  
- splashing when walking through water (animation? particle system?)  
- give dev team interactable and outline color rgb info  
- ~intro cutscene:~
  - ~oskar big jump~
  - ~oracle aura thing~  
- add flicker to walls    
- mossy:  
  - ~change colors to palette~  
  - should it flutter off and regrow?  
  - make more degrees of coverage until complete?  
  - be mentioned somewhere in narrative?  
- Need new ~model, texture, and~ sprites for Deroc rabbit 


## Development  
- ~inventory UI vine lines size/space fix (talked to Coleton about this one already)~
- title and cast texts need to move up to be centered in the first cutscene  
- blackout on "death" doesn't cover up the UI, it is still visible  
- make it so you can grab chamomile flowers whenever (maybe?)  
- make it so the chamomile quest can be repeated infinitely for the healing item  
- Mushrooms:
  - health should deplete in the same direction as the player's health  
  - the healthbar colors should be the same as the player's 
  - the flat white rectangle should be replaced with the scrolly UI elements like the player's  
- need a journal item that reminds you what to do when all the quests are complete  
- ~Bridget's name is spelled incorrectly in the credits...should be Kurr~  
- have more interactable items...apples that are healing, can pick any of them?  
- interactable and outline colors need to be adjusted to the palette  
- after talking to quartz, didn't get stoneskin and couldn't figure out how to get it but flint quest was active so should have had it

## Narrative  
- at the end of dialogue (Shash, Sheila, and others) there is weird colored/semi-transparent text  
- need to add powerstones to quests  
- since the oracle says the rabbits told him of their deeds should the rabbits walk to talk to the oracle after quest completion (will add more movement around the level from npcs and maybe they each have a line in case you try to talk to them during this walk)
- tully is also named brewer rabbit, is this on purpose or is it a hangover from before they had names?  
- change intro cutscene any mention of magic to pink


## Sound  
- it would be nice to have an array of sounds for each rabbit/rock character that could be cycled through or randomly chosen in dialogue  
- water sounds when walking/swimming  




# Notes taken during 3/14 playtest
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
