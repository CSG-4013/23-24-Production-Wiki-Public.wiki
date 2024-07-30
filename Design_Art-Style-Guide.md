[Free Template from Kshiraj Telang](https://www.slideshare.net/kshiraj/game-art-bible-secret-sauce-to-making-great-game-art)  

## Art Style
### Environment Scale
Trees and most other foliage are larger than life. There should be medium distance between points of interest, allowing the player to explore but not trek for ages. 
### Character Scale
Like the environment, the inhabitants of the zones are generally larger than the player. 
![image](https://github.com/CSG-4013/23-24-Production/assets/106645400/15ec8b0d-7ddc-49af-b452-0bbbc1c4bb33)
### Character Proportions
Due to the wide variety of species that will exist in this game, character’s defining proportions will be specific to species with minor variances to distinguish between otherkin within species.
#### Main Character
![image](https://github.com/CSG-4013/23-24-Production/assets/73131522/cf4dac52-8ccd-4866-bc79-45a74864c8ca)  
#### [Rabbits](Design_Art-Style-Guide_Rabbit-Village#rabbits)
![image](https://github.com/CSG-4013/23-24-Production/assets/73131522/299cd04f-ef97-4b58-b8ce-bdafb4c7ebc9)
![image](https://github.com/CSG-4013/23-24-Production/assets/73131522/0d8f839d-e1ce-4de8-b6a4-dae53e33eddd)
#### [Stonekin](Design_Art-Style-Guide_Stonehenge#stonekin)
![image](https://github.com/CSG-4013/23-24-Production/assets/73131522/3f2a0b9a-7f15-440b-a18b-e54725b4507f)  
#### [Goats](Design_Art-Style-Guide_Goat-Huts#goats)
### Technologies in Use
The lab that experimented in the zones was advanced. The lab exploited both magic and science to conduct their experiments, and utilized a teleportation systems to travel between the lab and the zones. The teleportation devices can only be activated with the use of a power source, a magical key (stone), and the proper genetic make-up. 
### Time Period
The game is set in a futuristic land where magic and technology are heavily intertwined. Each region that the player encounters began as an experimental pod. 
### Who Lives in the Environment  
- the Player/the Unbound  
- Rabbit people  
- Rock people  
- Goat people  (currently in game is a single goatkind)

## Character Art
### Style and Construction
### Posing
Posing will be 3D animations utilized by animation controllers. Animations during dialog will be minimal to limit the distraction from dialogue and a screen overlay. 
### Expressions
All facial expressions will be represented in 2D sprites within the dialogue system, leveraging common dynamic expressions such as happy, sad, angry, confused, shocked, and scared. 

## Level of Details  
All models are low poly. While this term can describe models between 100 and 10,000 polygons, our models adhere to the lower threshold. Environment models should have up to 400 polygons, while the NPCs should have between 1000 and 2000. Due to the implementation of the player's wearable inventory, the player character will have significantly more polygons, however, the visible mesh will fall within the identified range. 
### Differences of Detail in Narrative, Gameplay, and UI
The detail of the narrative is deep enough to inform further narrative and visual production. Gameplay will not present all of the narrative content but, that content will be used in the development of assets and quests and in managing the consistency of production throughout the game. The UI is minimal with 4k resolution. 

## Camera
### Camera FX
### Narrative/Story Sequences
TODO
### Gameplay Angle and Character Position
The camera is placed in a third person position behind the character. The avatar should take up roughly 1/4 of the vertical space on the screen. 

## Color Palette
### Color Swatches
![Pallet with hex codes](https://github.com/CSG-4013/23-24-Production/assets/106645400/163e5d20-7772-4606-b5e8-e6b583668123)
[Image Source](http://designmadeinjapan.com/magazine/graphic-design/the-rich-colors-of-studio-ghibli/)
### Varied Environments Between Zones
Each zone utilizes the same color palette, however, they all have individual qualities. 
## Texture and Surface
The overarching texture of the game is determined by the custom shader which utilizes a paper texture across all materials, watercolor effect, and crosshatched shadows. 
### Color/Albedo
The albedo for materials are flats or gradients to emphasize the qualities of the custom shader. Within Unity, the color/albedos are being used as base maps for materials.  
<img src="https://github.com/CSG-4013/23-24-Production/assets/106645400/8b5b7e19-c507-4bfd-a11e-635283c07804" width="250px" />
<img src="https://github.com/CSG-4013/23-24-Production/assets/106645400/3b6d222e-d68e-4296-82b3-7f983bf14a8b" width="250px" />
### Style
Flat colors, gradients, or simple shapes without details. 
### Size
Terrain textures are 1024 and material textures are 1024 or 2048. 
### Normal Maps  
In the shadows, the shader's crosshatch negates any normal maps, which leads to a disorienting and awkward effect so normal maps are largely avoided. There are some instances where normal maps are utilized such as in the stoneskin texture and rock people.  
## Materials  
Due to the vast number of trees and other environmental foliage present in the scene (terrain painted on the landscape), rendering is quite costly. In order to combat this we are utilizing texture atlases to maximize Unity's batch rendering and allow the game to run smoother and at a higher frame rate. 
### Helpful Resources
[Beginners Guide to Texturing 3D Models](https://www.youtube.com/watch?v=3g5YihV-fyA&t=32s)  


## User Interface
### Animations
No animation. 
### Menu Items and HUD
Note: These screenshots include the **Dev menu**. That will not make it into final builds. 
#### Pause Menu  
![image](https://github.com/CSG-4013/23-24-Production/assets/106645400/5d36cbb0-9406-4841-9c42-9cb623613a9c)  
<!--![Screenshot 2024-02-09 092132](https://github.com/CSG-4013/23-24-Production/assets/73131522/85e1c5cd-991e-4a53-94ae-d327570312a7)-->  
#### HUD  
![image](https://github.com/CSG-4013/23-24-Production/assets/106645400/688ca6e9-4e3e-4e95-a68f-705c685e1182)  
<!--![Screenshot 2024-02-09 092059](https://github.com/CSG-4013/23-24-Production/assets/73131522/eb1b9eea-11a3-4836-b401-0137f9d99e04)-->  
#### Inventory  
![image](https://github.com/CSG-4013/23-24-Production/assets/106645400/1be6a506-9fa6-4d0d-8205-abcc123ced19)  
<!--![Screenshot 2024-02-09 092215](https://github.com/CSG-4013/23-24-Production/assets/73131522/6f0a3adb-8798-4bcb-b93d-74104fd0ef24)-->  

### User Experience
### Interface Design Technique

## References
### Illustrations
### Photographs
### Commercials
### Videos and Movies
### Games
### Ads
### AI Generated