## Loading
Loading is handled automatically by the SaveManager when it first loads. You shouldn't need to manually load.

### Loading Event
After successfully loading, a UnityEvent is invoked. If you want to run your own function after the save system has loaded:

```C#
SaveManager.onLoaded.AddListener(MyFunction);
```

## Saving
To save the current variables in the SaveManager to the save file on disk:

```C#
SaveManager.instance.Save();
```

Could be used after completing a level for example.

### Saving Event

After successfully saving, a UnityEvent is invoked. If you want to run your own function after the save system has saved:

```C#
SaveManager.onSaved.AddListener(MyFunction);
```

## Getting save data
The SaveManager is a Singleton, so it can be accessed from any class without needing a reference:

```C#
SaveManager.instance.currentSaveData.audio.sfxVolume;
```

## Adding new save data
If you need to add your own save data for your system it needs to be added to the SaveData class.

In SaveData.cs:

```C#
public class SaveData
{
   public MyExcitingSaveData myExcitingData;
}

[System.Serializable]
public class MyExcitingSaveData
{
   public string myNewString = "Default value"
   public int myInt = 42;
   public float myFloat = 3.14159f;
}
```