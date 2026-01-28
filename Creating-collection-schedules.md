Crate collectors use a scheduling system to handle its collection process. To make this system work:
1. Create a `CollectionScheduleObject`.
2. Give it some schedule data.
3. Assign the object to a `CollectorScheduler` - either by code or in the editor.


# Collection Schedule Objects
The `CollectionScheduleObject` is a `ScriptableObject`. It can be created in the project window by right click -> Create -> Scriptable Objects -> CollectionScheduleObject. This contains an array of `TimedCrateRequirement` instances which define the schedule for collection. **Edit these values to define what the players should be collecting, and for how long that the collector will allow for that item to be collected.**

# TimedCrateRequirement

THIS PART IS A WIP 