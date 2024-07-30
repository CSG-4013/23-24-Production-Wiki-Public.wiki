## March 14, 2024
### General Bugs
- ~the map flickers when player scrolls around it~  
~```Known fix: Setting Player Object rotation to 0. (Waiting due to scene change required)```~  
```Fixed on Panic V2```
- ~there are no colliders on the teleporter~  
~```Known fix: Adding colliders. (Waiting due to scene change required)```~  
```Fixed on Panic V2```
- ~usagi does not give stick yet when feathered friends is complete~
- ~melee occurs while in dialogue~  
```Fixed on Panic V2```
- ~sprinting is allowed in water~  
```Feature not bug player swims faster we just don't have animation```
- ~chamomile tea clips through ground when given as reward~  
```Fixed on Panic V2```
- ~after player completed hopstacle course, j was not opening the quest menu~  
```Cannot reproduce```
- ~**The oracle does not have an interactible outline**~
- ~The rabbits have no colliders~

### Music bugs
- the music changes in the rock area near the teleporter
- it sounds like the player is jumping in water on land
- ~talking sound effects are not consistently used~

### Design Notes
- ~there are some underwater trees in the river~
- ~usagi is in the ground~
~```Known fix: Need to have Usagi from doll quest walk to bird quest area or swap out usagi model (Waiting due to scene change required)```~  
```Fixed on Panic V2```

### Narrative Notes/Bugs
- ~player didn't realize apple pie was complete upon talking to the rabbit afterwards (clarify dialogue?)~  
```Quest gets completed I feel this is obvious, but we could add clearer dialogue.```
- ~clarify which tree has interactable apples in dialogue~
- ~font in chamomile tea is not epic font~
- ~initial scroll position is messed up in quest menu-hides the title of quest~
- ~the dialogue that is shown when the player dies has the wrong font~

### Player Experience
- ~Attack system needs to be in tutorial~  
```Left click / Right click should be intuitive```
- ~more direction is needed in hopstacle course~
- ~usagi is in two places at once~  
```Fixed on Panic V2```  
- players would like different mouse sensitivities between menu and gameplay
```Low priority```