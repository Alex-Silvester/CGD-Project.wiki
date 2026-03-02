These are the objects players must take to the collection point to be dropped off and added to their score. They are spawned in the scene with the [crate spawner](https://github.com/Alex-Silvester/CGD-Project/wiki/Spawning-crates-with-the-Crate-Spawner) which will assign their crate-scoring values (through the `ICollectable` interface), though you can also customise crate damage behaviour through the prefab.

# Variables

## ICollectable properties
These are assigned by the `CrateSpawner`:
* `MaxScore` - Float representing the maximum score of the crate. This is to be assigned when the crate is initalised and ideally should not be modified.
* `Score` - Float for how much the crate is worth.
* `Tag` - The `CrateExtensions.CrateTag` to mark the crate with a tag and colour.
* `CanCollect` - Bool representing if the crate is valid for collection in the crate collector. Typically false when a crate is held.
* `GameObject` - GameObject reference through the interface.
All have public getters and setters aside from GameObject, which has no set. Despite this, they shouldn't ideally be modified once they have been spawned by forces outside of the crate itself.

## CrateObject variables
These can be edited in the inspector.
* `score` and `crateTag` - Implementations for the `ICollectable` properties, inspector-exposed so they can be read in the editor. 
* `UseColouredTags` - Bool to determine if the colour of the crate should be set by its tag. This can be set to false if the crate's visual is modified by something else.

The following variables are used to modify the crate damage behaviour:
* `collisionVelocityForCrateDamage` - Float representing the minimum `collision.relativeVelocity.magnitude' to register the crate as taking damage.
* `damageCoefficient` - Float which multiplies the damage based on velocity.
* `maximumScoreLossValue` and `maximumScoreLossPercentage` - Floats to define the maximum amount of damage the crate can take. The former is a numeric value and the latter is a percentage of the crate's score.

# Additional Notes
## Velocity-based Damage
Crates can take damage based on the velocity of their collisions; damage works by checking the velocity of the crate's impact during an `OnCollisionEnter` event and then reducing the score based on how **high this value is over the minimum value.** To modify this behaviour, adjust the following variables which spawn a crate in the `CrateSpawner`:

<img width="649" height="105" alt="image" src="https://github.com/user-attachments/assets/5f55e9ce-b796-4961-a312-0fb4f9d1b6d9" />

* `collisionVelocityForCrateDamage` determines the minimum velocity of the collision for damage to occur. When the collision occurs, any additional speed above this is considered in damage calculations.
* `damageCoefficient` is a multiplier for how much damage is taken. Damage is calculated by multiplying this value with the additional velocity beyond `collisionVelocityForCrateDamage`.
* `maximumScoreLossValue` is the maximum amount of damage the crate can take as a flat number. `maximumScoreLossPercentage` the same but represented as a percentage. These can be combined.

Additionally, crates may take damage when they are dropped by a forklift collision. You can similarly edit the velocity required for this drop to occur in the forklift prefab, in inspector-exposed `DrivingController.collisionVelocityForCrateDamage` variable.

## Score TMP Objects
The crate itself displays the score using TextMeshPro objects. These directly represent the score based on the `Score` property; editing this will also edit the text.

## Button Prompts
The crate contains a ContextualPromptSource object which allows it to display a prompt to a player. This currently represents whether a player forklift can grab or drop the crate.