NOTE: This may be updated with new information that isn't yet pushed onto the other branches as this system is still a WIP.

---

The 'particle effect system' allows individual components to choose and play a (customisable) particle system from a library of particle effects (not to be confused with Unity's Particle System - to clarify, 'particle effect' refers to the game object that plays a 'particle system'). The system is composed of two main parts, the `ParticleEffect` which contains a script and `ParticleSystem` to play, and the 'particle effect library' which houses and categorises particle effects.

This page will explain how the system works, how to add to the system, and how to use the system. 

# Particle Effect Library
This is a `ParticleEffectLibrary` scriptable object that can house a collection of `ParticleEffect`s. Each effect is refered with a unique internal name which scripts use to identify different effects. 

The main `ParticleEffectLibrary` is located at `Assets/Project Data/Prefabs/Scriptable Objects/ParticleEffectLibrary.asset`, though you can choose to make another particle effect from the "create asset menu" at `Create/Scriptable Objects/ParticleEffectLibrary`. **While all particle effects can exist on a single instance of this object, you could create multiple individual objects if you want to separate different types of particle effects.**

## ParticleEffectLibrary class

### ParticleEffectLibrary.Pair

```C#
public struct Pair
{
    public string name;
    public ParticleEffect particleEffect;
}
```
Struct used to give a name to a `ParticleEffect`. This serves the same practical functionality as a dictionary. *Note that the library serialises the script on the particle effect prefab, rather than the prefab itself*.

As `ParticleEffect` instances are intended to be a more derived version of this class, it may be necessary to cast the returned type into a more defined type. *This type should be the component that is on the prefab*.

### particleEffects
```C#
[field: SerializeField, Tooltip("The internal name of a particle effect and the particle effect script attached to the prefab, NOT the prefab itself.")]
public List<Pair> ParticleEffects { get ; private set; }
```
The internal list of the particle effects. This can be read by other scripts.

### libraryAudioMixerGroup
```C#
[Tooltip("This library's default audio mixer group which you could use when adding sounds to particle effects, via ParticleEffect.WithSound()")]
public AudioMixerGroup libraryAudioMixerGroup;
```

This allows you you to specify an `AudioMixerGroup`, intended for use whenever you want to call `ParticleEffect.WithSound()` from a particle effect that comes from *this* library.

### defaultMixer
```C#
public static AudioMixerGroup defaultMixer;
```
This is a globally accessible 'variant' of `libraryAudioMixerGroup`. It likewise shares the same intended use case, except not bound to any specific library. Additionally, this is used as the default mixer if `WithSound()` is not called with a mixer.

Note that this gets assigned by the following code:
```C#
static readonly List<ParticleEffectLibrary> instances = new();
private void OnEnable() => instances.Add(this);
private void OnDisable() => instances.Remove(this);

[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
static void SetMixer() => defaultMixer = (defaultMixer == null) ? instances.First().libraryAudioMixerGroup : defaultMixer;
```
**This has no effect how you use the system**; it all purely exists to give this variable an initial value.

### Play
```C#
public ParticleEffect Play(string effectName, Vector3 position = default, Quaternion rotation = default)
```
Play a named particle effect at a given position and rotation. 

**The name must exist in the `particleEffects` list**. This internally instantiates the particle effect into the scene, sets up its data, and calls `ParticleEffect.Play()` which will start the particle system **and then will destroy the object once the system stops playing**. 

It will return the particle effect it created, but note that it may be destroyed at a later frame. As `ParticleEffect` instances are intended to be a more derived version of this class, it may be necessary to cast the returned type into a more defined type. 

```C#
public T Play<T>(string effectName, Vector3 position = default, Quaternion rotation = default) where T : ParticleEffect
```
Same as `Play`, except it will return a casted version of the particle effect (this makes more sense later on). This is the same as calling `Play(...) as T`. The type `T` must inherit from `ParticleEffect`. 

### Get
```C# 
public ParticleEffect Get(string effectName)
```
Returns the an instantiated particle effect from the list. As `ParticleEffect` instances are intended to be a more derived version of this class, it may be necessary to cast the returned type into a more defined type.

This allows you to manually set up the particle effect and call play when it is needed, which may be necessary depending on what type of `ParticleEffect` is being called.

```C#
public T Get<T>(string effectName) where T : ParticleEffect
```
Same as `Get`, except it will return a casted version of the particle effect. The type `T` must inherit from `ParticleEffect`.

## Static strings
The class defines some strings of particle effect names which other scripts can access. These can be used as the names when calling `Play()` or `Get()`:
```C#
public static readonly string
    CrateCollisionSparks = "CrateCollisionSparks",
    Confetti = "Confetti";
```


# Particle Effects
Particle effects are handled as a prefab with a reference to a **component which inherits the `ParticleEffect` class** and contain a single `ParticleSystem`. The intention is to have various `ParticleEffect` classes which each define different behaviours for different particle effects. 

## ParticleEffect class
```C#
public abstract class ParticleEffect : MonoBehaviour
```
As this is an abstract class, you cannot create a component from it. Another class will inherit this class, which can be used as a component.

### ParticleEffect.ParticleSystem
```C#
public ParticleSystem ParticleSystem { get; protected set; }
```
A reference to the `ParticleSystem` that the effect will play. The code above is simplified; the actual component is stored in a private variable which is fetched once this property is first called.

### AtPosition
```C#
public ParticleEffect AtPosition(Vector3 position)
```
Effectively a shorthand for manually setting the position of the object's transform. It will return itself so you can chain these functions together.


### AtRotation
```C#
public ParticleEffect AtRotation(Quaternion rotation)
```
Effectively a shorthand for manually setting the rotation of the object's transform. It will return itself so you can chain these functions together.


### WithSound
```C#
public ParticleEffect WithSound(AudioClip clip, AudioMixerGroup mixer = default, float volume = 1f, float pitch = 1f, Vector2 pitchRandomise = default)
```
Adds an `AudioSource` component to the sound effect. It is assigned the `clip`, `mixer`, `volume` and `pitch` with it being randomised based on `pitchRandomise`. If the mixer is not supplied, it uses a default mixer based on the static variable `ParticleEffectLibrary.defaultMixer`. As such, you could call this function by only supplying the audio clip you want to play.

You can call apply function as many times as you want.

### Play
```C#
public virtual void Play()
```
This will play the `ParticleSystem`, and then start a coroutine which will destroy the object once the system stops playing (unless the particle system has looping set to true). This can be overriden in inheriting classes - make sure the system is configured first before calling `base.Play()`.

## Overriding ParticleEffect For Custom Behaviour
This class is intended to be inherited by something else to implement the particle effect. This is done like any other form of inheritance:
```C#
public class BasicParticleEffect : ParticleEffect { }

public class ColoredParticleEffect : ParticleEffect
{
    // ... Some variables ...
    public override void Play()
    {
        // ... Some setup
        base.Play();
    }
}
```
These are examples for how you could implement this class, and they already exist as components to use.

# How To Use This System

To create a particle effect from scratch:
- Ensure that you already have a class which implements `ParticleEffect` and the behaviour that you want.
- Create a prefab that has a `ParticleSystem` and `ParticleEffect` inheriting component. 
- If you are using a custom `ParticleEffect` type, make sure you implement the particle effect logic in that script's life-cycle (`Awake()`, etc.) and `Play()` functions.
- Customise the `ParticleSystem` to whatever is that you need.
- Add this prefab's `ParticleEffect` *script* to a `ParticleEffectLibrary`s list by dragging the prefab asset to the "particle effect" field. Give it a name that is unique to other effects in the library.

To use the particle effect in another class/script:
- Ensure the script has a reference to the `ParticleEffectLibrary` scriptable object.
- Call `ParticleEffectLibrary.Play()` and pass in the name of the effect to play (and a position/rotation if necessary).
- If you need to do work on the `ParticleEffect` first before playing it, you can call `ParticleEffectLibrary.Get()` to return the effect without playing it.
  - If doing work requires casting the `ParticleEffect` to a more defined type, you should cast the result from `Get()` or use `Get<T>()` instead (`T` is the type of particle effect you want to cast it to).

The particle effect will play and automatically destroy itself once the effect ends (if the effect is not looping).
Example usage in the `CrateObject` class:
```C#
[SerializeField]
ParticleEffectLibrary effectLibrary;

private void PlayCollisionSparks(Vector3 position, Quaternion direction)
{
    // Get the particle effect from the library and cast it to the relevant type.
    // The type has fields we need to configure before playing the effect.
    var effect = effectLibrary.Get<ColoredParticleEffect>(ParticleEffectLibrary.CrateCollisionSparks);

    // Assign the data on the ColoredParticleEffect class, in this case the colour.
    // Then, configure the position and rotation, then play the effect.
    effect.color = effect.emissionColor = crateTag.GetColourFromTag();
    effect.AtPosition(position)
          .AtRotation(direction)
          .Play();
}
```

# Other notes

- `BasicParticleEffect` is a component which you can use to make a particle effect that does not need any additional logic. You can simply call `ParticleEffectLibrary.Play()` for this kind of effect and you do not need to worry about anything else.
- This system is made in the way it is to make it easy to add new particle effects in a unified manner across various classes. The alternative is a singleton monobehaviour, but we have too many of those already (and the singleton pattern doesn't fit this system).