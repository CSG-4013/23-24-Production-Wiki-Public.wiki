# The NEW Dialogue System Userguide

Created by Krieger (with great assistance)

This is a detailed user guide for the new dialogue system implementing the Dialogue Editor external library. This system requires significantly less syntax than the previous version that used Ink, which makes it considerably more intuitive. That said, it has quite a few eccentricities. This document is intended to help you get started and troubleshoot any issues you may be facing. 

## Basic Setup

### Creating an NPC

The first step is to create an NPC. There is a simple NPC Interaction prefab found in Assets/Level/Prefabs/Quests-Traits-Dialogue/Dialogue that can be attached to an existing object. This prefab will handle the text popup, interaction trigger, and activating the dialogue window.

Things to watch out for:

- If the object you attach the NPC Interaction to has an adjusted scale the collider will also have that same scale. You can fix this by creating an empty parent for both objects and have them on the same level.

### Creating and Editing Dialogue

The Dialogue Editor system requires each conversation to be on its own game object. To do this, create a new empty object under the NPCCoversationList object and add an NPCConversation component to it. This new conversation object will need to be added to the conversation list, this is found in the NPC Interaction object under the NPC_Talk Interact script. 

To create the actual dialogue itself, you’ll need to open the Dialogue Editor window (found in Window/Dialogue Editor). While in the Dialogue Editor window, select the NPC Conversation you want to edit in the Hierarchy. This will bring up a dialogue tree. 

The first thing you should do is set your default fonts. Additionally, you will have to set the fonts of the root dialogue node. After you’ve done that, you can edit the dialogue in a node by clicking on it and changing it in the right side of the window. 

There are two kinds of nodes you can create, Speech nodes and Option nodes. Speech nodes are actual lines of dialogue while Option nodes are choices the player will receive. By default all Speech nodes will have only one option for the player to choose, that being “Continue”. If you want to change the text of this choice you can create a single Option node. 

If you would like to restrict the Option nodes available to the player, you can add Conditions on the edge between the Speech and Option node. To create a Condition you will need at least one Parameter to check. Parameters can be created by clicking anywhere within the window that isn’t a node and adding one in the right side window. Parameters can only be ints or bools and will not be saved between conversations.

If you would like to call external functions such as assigning or advancing a quest, playing a sound, changing the active conversation, or getting a value for a parameter this will require the use of events. The use of these events will be detailed in the Dialogue Events section.

Things to watch out for:

- When editing the dialogue in a prefab, saving changes to the dialogue is extremely finicky. If your changes aren’t saving try the following:

- After making changes to conversations in a prefab, move some arbitrary object (i.e. a conversation, the conversation list, etc.) by a small amount and then save. The changes to the conversation aren’t considered actual changes by Unity for the purposes of needing to save, however they will save when you make a change that Unity does consider significant.

- Make sure the correct conversations are referenced in the conversation list.

- Make sure your prefab isn’t overwritten in the scene. If the prefab is different from the scene try deleting and replacing the version in the scene.

- If none of this works and you can’t figure it out, message Krieger on Discord.

- Changing your default fonts will not change any existing dialogue nodes. If you want to change the font of all your dialogue nodes you will have to change them individually. 

- The Audio Options tab is not compatible with Wwise, we have a different method for playing sounds during dialogue detailed in the Dialogue Events section of this document.

## Dialogue Events (aka how you do everything else)

Events are the main way of making your dialogue interact with the rest of the game. They use a variant of the basic Unity event system, essentially triggering an event when the player reaches a certain dialogue node. In the events field, you can designate certain methods that will be called when the event is triggered. For ease of use, the NPC_Interaction prefab includes a DialogueFunctions script that contains most of the events you will need. 

Unfortunately it is not possible to return values from events, so if a method requires a return value you will need to set the name of the parameter will have to be passed in. 

Additionally, the parameters that can be passed by an Event are extremely restrictive. Only one value can be passed in an event and they can only be primitive data types. Because of these restrictions, the design of the dialogue functions 

### Changing Conversations

The most essential operation is changing dialogue. There are two basic operations to change the conversation, either advancing (moving to the next one in the list) or jumping to a specific index. For efficiency, these functions are both a part of the NPC_TalkInteract script instead of the DialogueFunctions script. On an index out of bounds, it will hold on the current conversation.

**NPC_TalkInteract.AdvanceConversation()**
	Changes the conversation to the next conversation on the list. Next time you interact with the NPC they will draw from the next conversation file.

**NPC_TalkInteract.ChangeConversation(int)**
	Changes the conversation to a specific index in the conversation list. Next time you interact with the NPC they will draw from the conversation at this index.

### Quest System Functions

Before performing any quest-related functions, it's important to first set the quest and, if necessary, the task that you're referring to.

**DialogueFunctions.SetCurrentQuest(string questName)**
	Sets the name of the Quest that is being accessed. The name should match exactly.

**DialogueFunctions.SetCurrentTask(string taskName)**
	Sets the name of the Task that is being accessed. The name should match exactly and the Quest should already be set.

Once you have set the Quest and Task, you can both check the status of quests and tasks and also find the progress of a given task.

**DialogueFunctions.ReturnIsQuestActive(string parameter)**
	Returns a bool that determines if the quest is currently active. Will return false if the quest is not given, inactive, or completed. Will return the boolean value to the specified parameter. The string name of the parameter should match exactly to its name in the conversation.

**DialogueFunctions.ReturnIsQuestInactive(string parameter)**
	Returns a bool that determines if the quest is currently inactive. Will return false if the quest is not given, active, or completed. Will return the boolean value to the specified parameter. The string name of the parameter should match exactly to its name in the conversation.

**DialogueFunctions.ReturnIsQuestCompleted(string parameter)**
	Returns a bool that determines if the quest is currently completed. Will return false if the quest is not given, inactive, or active. Will return the boolean value to the specified parameter. The string name of the parameter should match exactly to its name in the conversation.

**DialogueFunctions.ReturnIsTaskComplete(string parameter)**
	Returns a bool that determines if the task has been completed. Will return the boolean value to the specified parameter. The string name of the parameter should match exactly to its name in the conversation.

**DialogueFunctions.ReturnTaskProgress(string parameter)**
	Returns an int value of the progress of the task. Progress is a float in the quest system so if any quests have decimal progress they will be truncated. The string name of the parameter should match exactly to its name in the conversation.

**DialogueFunctions.ProgressTask(float progress)**
	Adds a float value of progress to the specified Task. Ensure that the Quest and Task are both set before calling. 

**DialogueFunctions.AssignQuest(string questName)**
	Assigns the specified Quest.
**DialogueFunctions.AssignQuest()**
	Overload, assigns the Quest that was previously set by **SetCurrentQuest**.
### Sound Functions

  Built with the help of Professor Lowrey, you can activate Wwise events by name from the conversation using the following:

**NPC_TalkInteract.PlayNPCSound(string wwiseEventName)**
	Broadcasts an event to Wwise, which will generate a sound from a given bank. The current soundbanks all have multiple sounds, one will be chosen at random. Current existing soundbanks include "Rock_Mutter" and "Rabbit_Mutter".

### TODO: Inventory System Functions

