# Item System User Guide
Coleton Wheeler

## Overview
* Each item is represented in the project by a scriptable object.
* There are a sizeable amount of options you can modify on the scriptable object to tune the behavior necessary for each item.
* Item actions are custom-defined snippets of codes defined in scriptable objects. An item can contain multiple item actions that will be performed on use.
* Adding the Item component to any GameObject will define that object as an item to be picked up.
* Communication between game logic and the inventory can be performed through simplified method calls.

## Item Defining
The process of defining a new item starts by creating a new scriptable object. Navigate to
> Assets > ScriptableObjects > Items > [Relevant Subfolder]

and create a new asset through
> Create > Item > ItemSO

![ItemSO_Creation](https://github.com/CSG-4013/23-24-Production/assets/48357584/e8591497-6136-4016-8cb9-c1dd457b262c)

The naming standard of ItemSO is to prefix the file name with ISO_[Name]. This ensures that the name of the item, the sprite, and any other related components will not be confused with the main scriptable object.

![image](https://github.com/CSG-4013/23-24-Production/assets/48357584/0fcee0a2-e088-4db9-bc14-9a49249b32e9)

Once the item is created, the inspector will contain settings available to customize the object functionality.

![image](https://github.com/CSG-4013/23-24-Production/assets/48357584/ba615740-6cd5-4e4e-8b7a-0da0736479fc)

**Item Name:** The item name to be displayed on the inspector and in the inventory.\
**Item Description:** The blurb of text shown when the item is selected in the inventory.\
**Item Icon:** The sprite that represents this item in the UI of the inventory.\
**Item Prefab:** A prefab created for a physical object of this item (with an Item component). Necessary for dropping behavior.\
**Is Collideable:** Will the player model collide with the physical model?\
**Item Type:** Only generic is available for now. This will eventually be used for inventory tabs and metadata.\
**Item Tags:** Applicable tags to apply on an item. In-depth descriptions are given in the tags section.

## Item Tags
### Equippable
Defines the ability for the player to equip this item to their character.\
![image](https://github.com/CSG-4013/23-24-Production/assets/48357584/3d7782f9-04e1-4a2c-abde-dd4ab8f8f5d2)

**Equip Region:** Defines where the item will be equipped. It is only holdable for now, potentially wearable in the future.\
**Is Two-Handed:** If it is holdable, does this item take up both hand slots?\
**Is Throwable:** Can the item be thrown from your hands by pressing the Throw button?

### Storable
Defines the ability for the item to be stored in an inventory.\
![image](https://github.com/CSG-4013/23-24-Production/assets/48357584/96817c6f-7028-441f-aa12-b1e57041e77f)

**Is Key Item:** Key item indicates that the item cannot be dropped from the inventory.\
**Is Stackable:** Will multiple copies of this item be stored in a stack.\
**Max Stack Size:** If stackable what is the maximum quantity it can be stacked to?

### Useable
Defines the functionality of an item being used by the player.\
![image](https://github.com/CSG-4013/23-24-Production/assets/48357584/914f9631-44aa-465e-9c85-dcb7cd4ea595)

**Actions:** An array of Item Action scriptable objects that will be performed on use. More on this in the Item Action section.\
**Action Name:** The visual label on what the action is. This will be displayed in the inventory button for use.\
**Can Use In Inventory:** Is this item useable from the UI of the inventory?\
**Does Destroy On Action:** Will the item be destroyed upon successful use?

## Item Actions
Item actions are defined snippets of code that can be applied to an item. All new custom code snippets should extend ItemAction. This forces you to implement the PerformAction() method.\
If the behavior of your action can be generalized, please define a generic version.\
An example of this is an apple healing the player. Rather than defining a new script named AppleItemAction, I defined a Heal ItemAction.\
All item actions are prefixed with IA.\
![image](https://github.com/CSG-4013/23-24-Production/assets/48357584/7ea0b8c5-670f-4bc0-8bd6-3408c4c147be)

Once your behavior is defined, you must create a new scriptable object instance of this action. To do this, create an asset menu shortcut.\
```[CreateAssetMenu(fileName = "IA_[ActionName]", menuName = "Item/Action/IA_[ActionName]", order = #)]```\
These will be created in
> Assets > ScriptableObjects > Item Actions > [Relevant Subfolder]

The IA scriptable object should have the prefix IASO_[ActionName]\
![image](https://github.com/CSG-4013/23-24-Production/assets/48357584/59263ae0-1239-4352-8400-478939a6b243)

Once your action is defined, you can assign this to an item through the Actions array on the Item scriptable object.\
![image](https://github.com/CSG-4013/23-24-Production/assets/48357584/7d8f25e9-96e1-4871-907e-3331ddd9b681)

## World Items
To place an item into the world all you need to do is give a GameObject the Item script component.\
![image](https://github.com/CSG-4013/23-24-Production/assets/48357584/7b46b40b-fd18-4832-8547-648e0f40a133)

All you must assign is the associated Interactable Outline as well as the ItemSO associated with this item. All other requirements are forced using RequireComponent.\
It is recommended to make a prefab for each item since dropping requires a prefab.

## Inventory Calls
### Singleton
The Player Inventory has a singleton for easier use.\
```Inventory = PlayerInventory.Instance;```

### Adding an Item
While this is handled already through typical item pickup methods, there may be cases when a script may need to give an item to the player. You can either add an entire slot to the inventory or an item with a quantity.\
```[Inventory].AddItemToPlayerInventory(ItemSO, quantity)```\
```[Inventory].AddSlotToPlayer(InventorySlot)```

### Checking for an Item
If you need to verify that the player has enough of an item in the inventory, the following method will return a boolean.\
```[Inventory].CheckForItemInPlayerInventory(ItemSO, quantity)```

### Removing an Item
Removing an item from the inventory is similar to checking for an item. It is important to note that if you do not have enough of an item, it will remove none rather than as much as possible.\
```[Inventory].RemoveItemFromPlayerInventory(ItemSO, quantity)```

