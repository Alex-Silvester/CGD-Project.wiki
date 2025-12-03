# Setup

`cratePrefab` must be a valid `ICollectable` - the given prefab should contain a `CrateObject` script, or any other script which implements `ICollectable`.

`spawnInterval` is the seconds for how long the spawner will wait before attempting to try spawn in crates. It should be greater than 0 (and you shouldn't be able to set it lower than 0 in the inspector).

`spawnGroups` use the `CrateExtensions.SpawnNode` struct to declare which points on the map (`Transforms`) should spawn a crate with the given `CrateExtensions.CrateTag tag`. **The given `Transform`'s children are used as the spawn points, not _this_ object itself.**

`spawnRequirements` use a `CrateExtensions.CrateRequirement` struct to define how many individual crates it should spawn for its tag.

# How It Will Work

The spawner will try to spawn crates every `spawnInterval` seconds. Each spawn point references the crate it spawned, so the spawner will only spawn at points which have a `null` reference to their spawned crate. All spawns are at random locations - the spawner will shuffle all possible spawn points before trying to spawn - and the spawner will only spawn as many crates tp fulfill its `spawnRequirements`.