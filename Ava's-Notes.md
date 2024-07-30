## April 24th, 2024. Playtests from my mom, dad, and our playtest session recently.
### General Bugs
- Bird's nest does not show up when using Stoneskin. Idk if it should, but still.
- You can get the stoneskin... skin... without ever stepping foot in stonehenge. You don't get the powers, though.
- Does the map still freak out if open while you're turning the camera or walking? Forgot to check.

### Music bugs
- None.

### Design Notes
- There is a giant patch of grass in Quartz's body. You can see it clip through her cheek.
- ~I might be tripping, but are Tsuki and Usagi growing in the intro cutscene? Or is my sense of scale wrong?~  
```Tripping (or feature)``` -Update: I was tripping. They get hidden behind the adults.
- My mom was unable to understand the mana bar. Do we *ever* explain what it is?
- Hard to break the rock Flint is stuck under.
- Flint is floating in the air... even before he starts walking.
 - Mom found the floating to be cute.
- is the **?** symbol the best thing for the mushroom map icons? Mom was unable to figure out what they meant.
- At least one of the Rabbits (and all of the Rocks) are not on the Map (icon-wise).

### Narrative Notes/Bugs
- "Why doesn't Oskar Jump?" -Mom when watching tutorial cutscene.
  - Also asked "Why don't I see the Oracle holding a stone?"
- "He said it (the hatchet) is in the orchard" -me. "No he didn't" -My dad.
  - I've noticed a lot of people either assume the hatchet is either going to go into their inventory or they can take it from the Mushroom quest-giver.
- *Cannot look at rock tracks out of order.*
  - My mom looked at the first one before getting the quest, then looked at the 2nd and 3rd after getting the quest... neither progressed the quest forward because they are not the one she needs to look at first.
- Struggled to break the rock Flint was under.
- Quartz is not animated for last part of... (crud I didn't write down which quest).
- First bit of Tully's dialogue (When labeled as "Brewer Rabbit") has no voice.
- Small chance Usagi gave us two sticks when beating "Feathered Friends" empty-handed.
  - Also Usagi's dialogue might reference Tsuki being in the same meadow... but he isn't. (Tsuki is the boy, right? I know I named them but I forgot.)
- I have a note that dialogue somewhere said "Event Jump." Idk where it is, but my guess is Hopstacle.

### Player Experience
- My dad saw "WASD *or* Arrow keys" in the tutorial and chose to use arrow keys. It was painful watching him have to pause to turn the camera.
- Mom said "Scroll is super slow" when looking at the button settings.
  - Speaking of, are we using those settings for anything? And do we even have controller support?
- ~My mom held the red ball for at least 5-10 minutes after the tutorial, believing it was an important item she'd need until the end.~
  - Maybe move the ball to the village, near where the kids go? Just as a fun thing to play with?
  - Also mom tried to shove the ball into her inventory several times.
- EVERYONE TRIES TO GRAB APPLES OFF THE WRONG TREES!
  - And even when they find the right tree, a lot of people try to grab the first 5 without jumping (4/5 can be gathered without jumping). Dad somehow did it all without moving his camera.
- Dad had hatchet in off-hand... main hand would move when attacking.
  - Mom cannot tell if the hatchet was actually doing damage or not. No indication if she is aiming it correctly.
- For different reasons, both my mom, my dad, and the other lady would get stuck on the Hopstacle course.
  - My mom was trying to spam-jump, desperate to climb.
  - The other lady (and dad) would get stuck because they wouldn't move the camera while walking.
     - it is a miracle my dad made it past the tutorial. 
- You can see the large rocks (I.E. Quartz) from across the map...
- Mom had complaints on sensitivity, but it might've just been my mouse (She claims it was fixed very early on).
- I know we said this is an open-ended game... but with how many people fail to get the Hop ability (and finish the tutorial)... should we think about this a bit more? 
## April 4, 2024
### General Bugs
- ~Usagi (still) does not give stick yet when feathered friends is complete.~
- ~You never actually give Tsuki his doll back when you complete the quest.~
- ~chamomile tea completely breaks when you equip it. The next item you equip will overwrite the tea, and you can never unequip the tea (until overwritten)~ ```Temporarily patched. Issue made ~CW```
- The mushrooms can shove the axe through the map's floor.
  - NOTE: I found this when I had EVERY MUSHROOM ON THE MAP in one condensed area.\
```This should probably be fixed by catching an items that fall out of map and spawning them at the player.```
- The map freaks out if open during certain actions.  
```Need more details```

### Music bugs
- ~Talking sound effects are not consistently used.~
- ~SO MANY DOOR OPENING EFFECTS! (I do not know if that is a bug or not)~  
```Not sure how to reproduce```
### Design Notes
- there is a gap in the colliders behind the village. Luckily, nobody fell through the map.
- ~I might be tripping, but are Tsuki and Usagi growing in the intro cutscene? Or is my sense of scale wrong?~  
```Tripping (or feature)```  
- ~~Please put the colliders back in for the hay bales.~~  
`Bridget fixed this`
- ~Tsuki never goes to the flower field.~

### Narrative Notes/Bugs
- ~Oskar's name is misspelt in Tsuki's Doll quest.~
- There's some missing punctuation in Oskar's quest.
- Sheila's outline thing is named incorrectly at the end of the Mushroom infestation quest.  
```Originally this was Deroc, but was changed. We will need to rethink NPC.```
- I accidentally locked myself out of the Hopstacle course quest. They kept telling me to go to Oskar despite having the ears.
  - I do not know what I did to do this.  
```I also do not know how to do this```

### Player Experience
- More direction for the Chamomile Tea quest.
- ~Maybe put the function of the J button in the tutorial?~
- "Map is too big" -Person I asked to playtest at the gaming lounge.
  - Complained about how long it took to walk for certain cutscenes and quests.
- ~Usagi is in two places at once (and Sheila, after the mushroom quest is beaten).~
- More complaints on sensitivity.  
```Skill issues (will try to add slider later)```