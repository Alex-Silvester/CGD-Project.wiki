# Existing Cheat Codes

To activate a cheat, you must be on the **main menu and hold the start button**. After 10 inputs, you will hear either a success or failure sound.

## Go to Level Select (Skip Lobby)
Up, Down, Up, Down, Left, Right, Left, Right, B, A

## Go to Playground Level (Racetrack)
Down, Up, Down, Up, Right, Left, Right, Left, B, A

## Big Head Mode
X, Y, X, Y, X, Y, X, Y, X, Y

## All Forklifts are Invisible
X, Y, B, X, Y, B, X, Y, B, A

## All Crates are Invisible
B, Y, X, B, Y, X, B, Y, X, A

## No Forklifts (Floating Chair)
Y, X, Y, X, Y, X, Y, X, Y, X

## Play as Cowboy Bean
LT, RT, X, Y, B, LT, RT, Lt, RT, A

# How it works
There are three parts to make a cheat work:
* **Cheat Code**. This is a Scriptable Object that holds the required input code and a reference to a Cheat Action that will happen when the code is inputted successfully. This holds the IsActivated() function you will need to call.
* **Cheat Action**. This will run code in the DoAction() function when the cheat is activated. Note this is different than the Cheat Implementation, as Cheat Action can't know about anything outside of the main menu scene. You can use the base Cheat Action Scriptable Object if you don't want to anything to happen. Without a Cheat Action, the IsActivated function can still be used in a Cheat Implementation.
* **Cheat implementation**. This is the C# script (either on its own or part of a larger script) that will have at minimum a reference to the Cheat Code Scriptable Object and an "if statement" that checks if the Cheat Code is active.

# Getting cheat code active status

```C#
	[SerializeField] private CheatCode cheatRequired;
	
	private void Start()
	{
		if (cheatRequired.IsActivated())
		{
			Debug.Log("As Sun Tzu says, cheat codes are the key to victory.");
		}
	}
```


# How to add new cheat codes
## Cheat Scriptable Objects
1. Create a Cheat Code ScriptableObject.
1. Set the required inputs to activate.
1. Set the Cheat Action (optional)
1. Add the new Cheat Code to the Cheat Manager prefab array

## Cheat Implementation
1. Use an existing or create a new cheat implementation script. This will have a reference to the Cheat Code and use its IsActive() function to determine whether the specific code should run.