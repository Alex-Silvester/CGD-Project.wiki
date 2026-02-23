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