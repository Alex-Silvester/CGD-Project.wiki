The typical setup for the crate spawner should look like this:

<img width="655" height="993" alt="image" src="https://github.com/user-attachments/assets/0f58cee4-a14c-416b-aaa8-e3a3e93a5827" />

# Setup

`cratePrefab` must be a valid `ICollectable` - the given prefab should contain a `CrateObject` script, or any other script which implements `ICollectable`.

`timer` will be the Timer component attached to the crate spawner prefab. This should have its variables already assigned by the CrateCollector.cs script.

`spawnRequirements` use a `CrateExtensions.CrateRequirement` struct to define what groups of crates will spawn with what values. There is a lot of information to configure for each spawn set:
* `parentTransform` is a game object's `Transform` whose children are used as the spawn points for _this_ spawn group. Ensure that the positions for all children of this game object are at places where you want crates to spawn.
* `tag` is the `CrateExtensions.CrateTag` to determine which type of crate is spawned. These tags directly map to different colours.
* `spawnCount` determines how many crates will spawn for this group. As there can be multiple spawn positions, the spawner will randomly distribute crates to these points.
* `damageBehaviour` describes how the crate will respond when taking impact damage. These include: 
* `collisionVelocityForCrateDamaage` is how fast the crate must be travelling at impact for it to take damage. Increase this value to make the crate harder to damage.
* `damageCoefficient` is the damage multiplier when the crate takes damage.
* `maximumScoreLossValue` and `maximumScoreLossPercentage` describe how much damage the crate can take. 

Information about crate damage is explained further [here](https://github.com/Alex-Silvester/CGD-Project/wiki/Interactable-Crates#velocity-based-damage).

## Step-By-Step

1. Add elements to the `SpawnRequirements` list. For each new element:
2. Provide the element with a `ParentTransform`. *The children's `Transform`s of the this object will be where this spawn group will spawn its crates.
3. Assign a `CrateTag` to this element.
4. Assign a `SpawnCount`, which will be how many crates are spawned for this specific group. *Note that this must be a number less than or equal to the number of children in the `ParentTransform` object.
5. Assign a `Score`.
6. Adjust the damage behaviour statistics; in order these include:
  a. The minimum velocity the crate has to be travelling to take damage.
  b. The multiplier of damage the crate takes, *multiplied by the difference in velocity in between fast the crate is going on collision versus the minimum velocity for damage*.
  c. The maximum value that the score can be reduced by damage, as a flat number.
  d. The maximum value that the score can be reduced by damage, as a percentage of its maximum score (that is, whatever you put in the `Score` part).
  e. Note that if you want the crate to be destroyable, set (c) to a number greater than the crate's score, or (d) to 1.
7. If you want to visualise the positions that crates spawn, at the bottom of the component are 'Editor utilities' that draw boxes at the positions that the crates spawn at. You can customise when they are drawn and how large they are by adjusting those values.