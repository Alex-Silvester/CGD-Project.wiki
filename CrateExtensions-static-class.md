The `static CrateExtensions` class contains additional functions, enums and structs which the crate system uses.

# Structs

## CrateRequirement

```C#
[Serializable]
public struct CrateRequirement
{
    public CrateTag requiredTag;
    public int requiredCount;
}
```
Defines a requirement of crates for a tag. This is used by the `CrateSpawner` to determine how many crates it should spawn for each tag, and the `CrateCollector` to manage its quota.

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
Each possible type of tag which a crate can have. While it would be possible for crates to have multiple tags by combining bitmasks, the crate systems currently do not support this.

You can new tags to the `CrateTag` enum if you want to define additional tags.

# Functions

## GetRandomCrateTag
```C#
public static CrateTag GetRandomCrateTag()
```
Returns a random `CrateTag`.


## GetColorFromTag
```C#
public static Color GetColourFromTag(this CrateTag tag)
```
Returns a `Color` from a given `CrateTag`. As some tags may correspond to a literal colour, this function can return the `Color` instance of that tag.
Note: this function can be used by calling it normally - `GetColourFromtag(SomeTag)` - or from a `CrateTag` instance - `SomeTag.GetColourFromTag()`.
