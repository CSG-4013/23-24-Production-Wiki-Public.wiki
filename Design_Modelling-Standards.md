## Asset Naming Conventions
Most examples are from [High Priority: Naming Conventions](https://highpriority.com/naming-conventions/)
### General Rules
- [All names use **PascalCase**](#Pascal-Case-Examples)
- [Asset type determines **prefix**](#Prefixes) 
	- [Only **textures have a suffix**.](#Texture-Suffixes)
- [Use **2 digits for family numbering followed by 1 letter for variations**](#Family-and-Variant-Numbering)
- Use **underscores to split** the prefix, asset name, numbering, and suffix
- [**One folder per asset** and its dependencies](#Folder-Structure)
- The general format is `[Prefix]_[AssetName]_[Family numbering][Variation letter]_[Suffix].[Format]`
#### Example
```
[  Folder : RoofTiles_01  ]
SM_RoofTiles_01a.fbx [mesh]
T_RoofTiles_01a_C.png [color or albedo or diffuse]
T_RoofTiles_01b_C.png [variation of color map]
T_RoofTiles_01a_R.png [roughness]
T_RoofTiles_01a_M.png [metallic]
T_RoofTiles_01a_N.png [normals]
T_RoofTiles_01a_A.png [AO]
M_RoofTiles_01a [material]
M_RoofTiles_01b [same material, but uses the 01b_C texture]
```
### Pascal Case Examples
| Good Example | Bad Example |
| ---- | ---- |
| BlackColor | blackColor |
| TimeUTC | Time UTC |
| RedCat | Redcat |
| ComputerRAMSize | ComputerRAMsize |
### Prefixes
| **Prefix** | Description |
| ---- | ---- |
| **SM_** | 3D files. Static Meshes, Weapons, Foliage, Props with just a few joints for function. |
| **SK_** | 3D files that contain humanoid or animal skeleton joint rigs |
| **T_** | Texture |
| **M_** | Material |
| **MI_** | Material Instance |
| **MF_** | Material Function |
| **MPC_** | Material Parameter Collection |
| **J_** | Joints / Bones |
| **SH_** | Shader |
| **P_** | Particle System |
| **A_** | Animation (clip) / Animation Sequence |
| **AC_** | Unity Animation Controller |
| **ABP_** | Animation Blueprint |
| **PP_** | Post Process |
| **MT_** | Morph Target |
| **S_** | Sounds |
| **SC_** | Sounds Cue |
| **BP_** | Unreal Blueprint |
| **Unity Prefabs** | Are named the same as the asset they house. Eg, SM_BigTree_01a |
### Texture Suffixes
| **Suffix** | Description |
| ---- | ---- |
| **_C** | **C**olor map (diffuse or albedo)  <br>[Optional 4th channel = Height or Transparency/Opacity] |
| **_T** | **T**ransparency / Opacity mask |
| **_M** | **M**etallic mask |
| **_R** | **R**oughness mask |
| **_S** | **S**moothness (Inverted roughness map) |
| **_N** | **N**ormal map |
| **_A** | **A**mbient Occlusion mask |
| **_E** | **E**missive map |
| **_H** | **H**eight mask |
| **_D** | **D**isplacement map (Often a blurred height map re reduce artifacts) |
| **_MRA** **(Combined mask)** | Mask map combined  <br>[R=Metallic, G=Roughness, B=AO, 4th channel = Emissive, Height or Other] |
| **_MADS** **(Unity HDRP mask)** | Mask map combined  <br>[R=Metallic, G=AO, B=Detail Map, 4th channel = Smoothness] |
| **_MS** **(Unity URP mask)** | Mask map combined  <br>[RGB=Metallic, 4th channel = Smoothness] |
| **_I** | Color ID masks or color channel map |
| **_U** | Subsurface mask |
### Family and Variant Numbering
There are two parts to numbering files: The number, and the letter. 
Example: T_ObjectName_01a_C

#### Family Numbering
The **number** is used to identify **Family Numbering**: A completely new asset but within the same family. 
For example:

```
SM_WillowTree_01a
SM_WillowTree_02a
```

These are two different tree models, but part from the same WillowTree family.

#### Variant Lettering
The **letters** are for **variations within the same asset**. These are most commonly used for texture variations. 
For Example:

```
M_WillowTree_01a
M_WillowTree_01b
```

Both of these are for the same model (the SM_WillowTree_01), but the ‘b’ variation has a different leaf and bark color. That’s why it uses a different letter to easily identify the variant of the same object.

### Folder Structure
Folder per “object”
Each “object” and its dependency files get their own folder. 
#### Small Example
```
Content/Environments/Props/BigTree_01/…
    …/SM_BigTree_01.fbx
    …/T_BigTree_01_C.tga
    …/T_BigTree_01_M.tga
    …/T_BigTree_01_R.tga
    …/T_BigTree_01_N.tga
    …/M_BigTree_01.mat
```
#### Larger Example
```
Content/…
…/Characters
…/Vehicles
…/Weapons
…/Effects
…/Environments
…/   …/Terrain
…/   …/Background
…/   …/Props
…/   …/   …/BigTree_01 [ Game ready export files go here ]
…/   …/   …/   …/ [ SM_BigTree_01 ]
…/   …/   …/   …/ [ T_BigTree_01_C ]
…/   …/   …/   …/ [ T_BigTree_01_M ]
…/   …/   …/   …/ [ T_BigTree_01_R ]
…/   …/   …/   …/ [ T_BigTree_01_N ]
…/   …/   …/   …/ [ M_BigTree_01 ]
…/   …/   …/   …/Source [ Authoring source files go here. Not included in the game engine ]
…/   …/   …/   …/   …/ [ Modo, 3Ds Max, Maya, etc ]
…/   …/   …/   …/   …/ [ Zbrush ]
…/   …/   …/   …/   …/ [ Photoshop ]
…/Materials [ Global tile-able materials and their dependency files go here ]
…/   …/CobbleStone_01
…/   …/   …/ [ T_CobbleStone_01a_C ]
…/   …/   …/ [ T_CobbleStone_01a_M ]
…/   …/   …/ [ T_CobbleStone_01a_R ]
…/   …/   …/ [ T_CobbleStone_01a_N ]
…/   …/   …/ [ T_CobbleStone_01a_D ]
…/   …/   …/ [ M_CobbleStone_01a ]
…/   …/   …/   …/Source [ Authoring source files go here. Not included in the game engine ]
…/   …/   …/   …/   …/ [ Modo, 3Ds Max, Maya, etc ]
…/   …/   …/   …/   …/ [ Zbrush ]
…/   …/   …/   …/   …/ [ Photoshop ]
…/Shaders
…/Scenes or Maps
…/Sound
…/UI
…/Gameplay
…/Volumes
```

## Handheld Asset Orientation Guidelines
Each object created to be held in the hand should have the origin adjusted in Blender. The origin should be at the point the hand will grasp on the object. 

<img width="591" alt="Screenshot 2024-02-06 133321" src="https://github.com/CSG-4013/23-24-Production/assets/106645400/936df7a9-2120-4186-b87f-59150238ea4e">

The object direction should be oriented with forward facing the negative X direction. In the example image below, the blade edge of the hatchet should be the forward side, and thus is oriented to be in the -X direction. Take the time to figure out what the forward face should be when the player is holding it and orient the model appropriately. 

<img width="542" alt="Screenshot 2024-02-06 133338" src="https://github.com/CSG-4013/23-24-Production/assets/106645400/5d160513-8b48-4c9b-a397-8310a204629f">

All handheld objects should be exported with Y up selected. Be sure all transforms have been applied before putting them into the Unity project. 

<img width="210" alt="Screenshot 2024-02-06 134336" src="https://github.com/CSG-4013/23-24-Production/assets/106645400/80f792fb-8f94-44f5-8ab1-5d62eda6313e">
