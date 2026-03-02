The `static CrateExtensions` class contains additional functions, enums and structs which the crate system uses.

# Structs

## SpawnRequirements

```C#
[Serializable]
public struct CrateRequirement
{
    [Serializable]
public class SpawnRequirements
{
    [Tooltip("This must be the game object whose child transforms are used as spawn points.")]
    public Transform parentTransform;
    public CrateTag tag;
    public int spawnCount;
    public int crateScore;
    public DamageBehaviour damageBehaviour;

    /// <summary>
    /// Map of spawn points and the crate they are parented to
    /// </summary>
    public Dictionary<Transform, ICollectable> instances;

    /// <summary>
    /// Number of crates this requirement has spawned (i.e. instances which aren't null)
    /// </summary>
    public int Spawned => instances.Values.Count(item => (UnityEngine.Object)item != null);
}
```
Defines a spawning requirement of crates for a tag. This is used by the `CrateSpawner` to determine its spawn groups; how many crates to spawn of a specific tag. These values can be edited in the inspector for the `CrateSpawner`.

A notable variable in this is the `instances`. This is a map which pairs a crate's parented `Transform` to the crate itself, which is used to identify how many crates are spawned. Some values in the list may be null, so it's not a smart idea to try do work on all items in the list without first checking.

## DamageBehaviour

```C#
[Serializable]
public struct DamageBehaviour
{
    [Tooltip("Collision velocity threshold for the crate to take damage. Higher values means the crate's velocity must be higher when colliding for damage.")]
    public float collisionVelocityForCrateDamage;

    [Tooltip("Damage multiplier, applied to the collision velocity above the collisionVelocityForCrateDamage threshold.")]
    public float damageCoefficient;

    [Tooltip("Maximum damage the crate can take as a numerical value."), Min(0f)]
    public float maximumScoreLossValue;

    [Tooltip("Maximum damage the crate can take as a percentage of the crate's maximum score."), Range(0f, 1f)]
    public float maximumScoreLossPercentage;

}
```
Defines how crates will take damage, across four variables. This is primiarly a part of the `SpawnRequirements`, where these values can be edited per spawn group to adjust how a group of crates takes damage. The `CrateObject` class uses these values to determine how it should take damage. For more information see [here](https://github.com/Alex-Silvester/CGD-Project/wiki/Interactable-Crates#additional-notes).

## ScheduleQuota
```C#
[Serializable]
public struct ScheduleQuota
{
    public CrateTag requiredTag;
    public float requiredScore;
    [Min(0f)]
    public float timeLimit;
}
```
Defines a _quota_ (minimum score required from dropping off specific crates within a time limit) that is a part of a greater _schedule_ (set of quotas). Mainly used by `CollectionScheduleObject` and the `CollectorScheduler`.

## SpawnNode
```C#
[Serializable]
public struct SpawnNode
{
    public Transform transform;
    public CrateTag tag;
}
```
Defines a node for a crate to spawn at. The `transform` will be where the crate spawns from **and** its parent, and the `tag` will be given to the crate it will spawn.

# Enums

## CrateTag
```C#
public enum CrateTag { Red, Green, Blue }
```
Each possible unique type of tag which a crate can have. You can add new tags to the `CrateTag` enum if you want to define additional tags. Multiple crates can share the same tag but can vary in other aspects.

# Functions

## GetRandomCrateTag
```C#
public static CrateTag GetRandomCrateTag()
```
Returns a random `CrateTag`. _Currently unused._


## GetColorFromTag
```C#
public static Color GetColourFromTag(this CrateTag tag)
```
Returns a `Color` from a given `CrateTag`. As some tags may correspond to a literal colour, this function can return the `Color` instance of that tag.
Note: this function can be used by calling it normally - `GetColourFromtag(SomeTag)` - or from a `CrateTag` instance - `SomeTag.GetColourFromTag()`.

## ShuffleList<T>
```C#
public static void ShuffleList<T>(List<T> list)
```
Generic function which performs a Fisher-Yates shuffle on a given list. This can be used with arrays by converting the array into a list through [`ToList<TSource>()`](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.tolist?view=net-10.0).