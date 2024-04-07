## File Format
**Put all scripts into a subfolder of the “Assets/Scripts” folder. **

- Each **system should have its own folder** in Assets/Scripts. 
	- for example: Scripts/Player
- **Avoid creating a script from the inspector window** as it will automatically put it in the /Assets directory.
- **Name scripts descriptively**. The purpose of the script should be clear from the name.
	- DON'T PUT “SCRIPT” IN THE NAME OF THE SCRIPT. It is too general and probably means it should be broken down into different scripts.

## General Coding Standards
- No bugs, fatal errors, or infinite loops!
- Exception handling
	- Use Debug.Assert(condition, message) to check for errors
	- If your code is dependent on an error that is a bug
- Try to avoid single line statements 
	- i.e. if (this) runMethod(); 
	- (although I understand they look cleaner)

### Variables
- Use the attribute \[SerializeField] for private fields that you want to be visible in inspector
- Have clear and concise Variable Names
	- Avoid “count”, “temp”, “a”, “temp2” etc.
	- Be descriptive, short phrases are best
	- If you can’t tell the purpose/usage of the variable from the variable name it is a bad name
	- Don’t put the classname in the variable
		- For an “Item” class use “Name” instead of “ItemName”
	- Name bool variables with verbs 
		- “\_isEnabled”, “\_hasCollider”, etc.
### Comments

- Add comments often!
- At the top of your script add your name so we know who wrote it
- For every method
	- Use the built in XML shortcut “///” then add a clear description
- Add helpful tooltips for serialized variables \[SerializeField,Tooltip(“AddDescriptionHere”)]
- For global variables (that are not serialized)
	- Use the build in XML shortcut “///”
- If you have to add comments inside a method that usually means you should separate it into more methods.
### Unity Methods
- Avoid using Update, FixedUpdate, LateUpdate (when possible)
	- If you have to reference a component in the update function => cache it in awake or start instead of using GetComponent\<T>() in an update call.
	- Use events instead of relying on update (when possible)  

- Start vs Awake (generally)
	- Use awake to reference components and variables on the same object as the script
	- Use start to reference components and variables on other objects  

### Assemblies
- Each system should get their own assembly. 
- This will help limit dependencies and shorten compile time
- [More information on assemblies](https://docs.unity3d.com/Manual/ScriptCompilationAssemblyDefinitionFiles.html)
![A project broken out into individual assemblies](./Images/TechnicalStandards-UnityMethods-Assemblies.png)
### Events
- Decouple scripts by using events. Either UnityEvents or c# event. 
- Make sure to remove the listener on disable.
- Generally, use UnityEvents if it needs to show in the inspector and c# events if it does not.
- Try to avoid setting events from the inspector as it will increase the time it takes to set up new scenes. (unless the event calls something on a prefab)
### Methods
- Every method should have one (or two) function(s)
	- If you have a giant method break it down into smaller methods
	- Keep your methods as generalized as possible
- Avoid having artifacts in method:
```
// method name implies return name but actually modifies the name first
string GetName() {
	Name = “Name is ” + Name;
	return Name; 
}
```

## Code Naming Conventions
| Variable Type | Naming Convention |
| ---- | ---- |
| Serialized Fields | *m_FieldName* |
| Private Varibles | *fieldName* |
| Booleans | *\_isSomething*, *\_hasSomething*, etc. |
| Public Variables | *FieldName* |
| Public Properties | *PropertyName* |
| Methods | *MethodName* |
| Interfaces | *INameOfInterface* |
```
class ExampleClass : MonoBehaviour, IExampleClass
{
	[SerializeField]
	private type m_ExampleName;
	
	private type _exampleName;
	
	public type ExampleName;
	
	private returnType ExampleMethodName(int varName) {}
	
	//Use properties instead of public fields.
	//Ex.
	private string _name; // Field
	
	public string Name => _name 
	// Property (returns _name and doesn’t allow modification of _name)
	//OR 
	public string ExampleName { get => _name; private set => _name = value; } 
	// Property acts as a getter and setter for _name. Can add private for more control
	// Essentially works as an auto implemented getter/setter
}

```
