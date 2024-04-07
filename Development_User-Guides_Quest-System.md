# Quest System User Guide

Created by Krieger

### How the Quest System Works

The system utilizes Quantum Tek’s Quantum Quest system. The documentation for the system is currently incomplete so anything you will need to know about it will be documented here. Essentially it holds a database of QQ_Quest and QQ_Task items and their connections in a QQ_QuestDB. These quests can then be accessed from the DB via a QQ_QuestHandler.

### What the Scene Needs

You will need the QuestSystem prefab found in the Quest Prefabs folder. If you want an NPC to assign quests through dialogue you will also need a DialogueSystem prefab from the DialoguePrefabs folder.

## Quantum Quests

### How to Create a Quest

To create the Quest itself, in the appropriate folder click Create/Quantum Tek/Quantum Quest/Quest. This will create a QQ_QuestSO object. This object can’t be directly edited in the inspector, you will need to use the Quest Editor window. 

In order to use the Quest Editor, you will also need to create a NodeDB associated with your Quest. NodeDBs are purely for the Quest Editor and won’t have any effect on the quests once they’re completed. To set one up all that you need to do is create one (same menu as the quest) and drag or select your Quest in the DataDB field. From that point on, when you select that NodeDB in the project menu, you will see a graph of your quest in the Quest Editor window.

### How to Edit a Quest

With your NodeDB selected, you should be able to see a window with a box containing three fields in the Quest Editor. That box is the Quest node, it contains the information about the quest itself. The Name field is the key to finding the Quest itself. At present it is not displayed in the Quest Journal so it can be named in a way that is easy to reference. As it is currently being used, the description functions as the quest title in the Quest Journal. NPC name is currently unused so inputting information in it is optional at this time.

To add something that has to be done for the Quest you will need to create a Task. To create one, right-click within the Quest Editor and click Add Task. This will create a Task Node similar to the Quest node with four fields. The Name field is similar to the Quest name, it's the key to finding the Task within the Quest and won’t be shown in the Quest Journal. The Description field is what will be displayed as the description of the Quest in the Journal when this is the active task. The Max Progress field specifies how much progress is needed to complete the task (anything from collect X items to jump X feet etc.). If the Task doesn’t have defined numerical progress then this can be left as 1. The Optional field denotes if this Task is required to complete the Quest.

To attach the Task Node to the Quest Node, right click on the small blue box on the right of the Quest Node and click Attach to Node then click on the small blue box on the right of the Task. You can also link multiple Tasks together in the same way, meaning the previous Task will have to be completed to unlock the next. It is not advised to have branching paths at the moment as the functionality is not complete. Below is an example of what a quest might look like:

![](https://lh7-us.googleusercontent.com/mBwCB_lYf_2IUSbwfaYWoaGW1urq-FaRf0_yYSF45e3fXmvVGh1uEzwOJwySP4TC3r4b-OSNrVAxbHUqc3DwXus5jFDcmvwfT2HJyRAqF1U1E079QYhD_z76z63nVXCusJc5Hwv3muiWQn2m_JCNqbo)

Finally, to implement a Quest into the quest system, it will need to be added to the QQ_QuestDB object called QuestDB found at Scripts/Quest Scripts/Quest Scriptable Objects. Add it to the list called Quests. Once it is in here it can be assigned by the QuestManager script.

## QuestManager.cs

QuestManager.cs is the singleton class that accesses all the QuantumQuest information as well as relaying it to the QuestJournalUIManager. Any and all quest-related calls should be directed through QuestManager. You can access the instance of the QuestManager using QuestManager.Instance.

### Public Methods

**public QQ_QuestStatus GetQuestStatus(string questName)**

Fields:

* questName - The name of the Quest stored in the QQ_QuestSO object
    

Description:

* Returns the QQ_QuestStatus of the specified quest. 
    

Returns:

* The QQ_QuestStatus enum of the specified quest, values can be NotGiven, Inactive, Active, Completed, or Failed, though currently Inactive, Active, and Completed are the only ones in use
    

**public float GetTaskProgress(string questName, string taskName)**

Fields:
* questName - The name of the Quest stored in the QQ_QuestSO object
* taskName - The name of the Task stored in the QQ_QuestSO object
    
Description:
* Gets the progress of a task on a quest
    
Returns:
* The progress of the specified task or -1 if the quest or task are not found
    

**public bool IsTaskComplete(string questName, string taskName)**
Fields:
* questName - The name of the Quest stored in the QQ_QuestSO object
* taskName - The name of the Task stored in the QQ_QuestSO object
    
Description:
* Returns the completion status of a task.
    
Returns:
* True if the task is complete or False if either the task is incomplete or if the quest or task are not found.
    
**public void AssignQuest(string questName)**

Fields:
- questName - The name of the Quest stored in the QQ_QuestSO object
    
Description:
- Assigns a quest from the QQ_QuestDB to the QQ_QuestHandler stored in the QuestManager and sets the quest to active. Adds the quest to the list of currently active quests.
- If there is currently nothing in the Quest Journal, this quest and its first task will be added to the Quest Journal. If all previous tasks are completed and removed from the Quest Journal, this quest will be added to the Quest Journal.
    
**public void ProgressTask(string questName, string taskName, float progress)**
Fields:
- questName - The name of the Quest stored in the QQ_QuestSO object
- taskName - The name of the Task stored in the QQ_QuestSO object
- progress - Amount to progress the task
    
Overload: public void ProgressTask(string questName, string taskName) 
- Defaults progress to 1
Description:
- Adds the specified amount of progress to a Task if the Quest that contains the Task is active and the Task is not marked as complete.
- If the Task is completed by the added progress, it is removed from the Quest Journal if it was currently there and replaced with the next task on the Quest.
- If completing the task completes the Quest, the Quest is removed from the Quest Journal if it was currently there and replaced with the next active Quest. The Quest is then marked completed and removed from the list of active Quests.