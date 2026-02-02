Crate collectors use a scheduling system to handle its collection process. To make this system work:
1. Create a `CollectionScheduleObject`.
2. Give it some schedule data.
3. Assign the object to a `CollectorScheduler` - either by code or in the editor.


# Collection Schedule Objects
The `CollectionScheduleObject` is a `ScriptableObject`. It can be created in the project window by right click -> Create -> Scriptable Objects -> CollectionScheduleObject. This contains an array of `ScheduleQuota` instances which define the schedule for collection, and the bonus score mulltiplier for achieving the quota. **Edit these values to define what the players should be collecting, and for how long that the collector will allow for that item to be collected.**

# ScheduleQuota
A part of `static CrateExtensions`, the `ScheduleQuota` object has three fields to fill in:
```C#
public CrateTag requiredTag;
public float requiredScore;
public float timeLimit;
```
`requiredTag` is the crate tag which a crate needs to count towards the quota.
`requiredScore` is the minimum amount of score needed for the quota to be successful.
`timeLimit` is the amount of seconds that the quota will be active.

# Collector Scheduler
For the schedule to be used by a collector, it must be assigned to a `CollectorScheduler.scheduleObject`. This can only be done in the inspector for now. `CollectorScheduler.StartSchedule()` can be called to make that scheduler run through the schedule object's schedule, though this should ideally be invoked by `CrateCollector.StartCollector()`, which will also call the aforemenioned function alongside correctly setting up the functionality of the collector.

# Reading the state of collection
You can subscribe to events between the collector and scheduler to read how progress is going:
## In CrateCollector
**Note that these events are all private.**
```C#
UnityEvent<ScheduleQuota> onRequirementUpdate
```
Fired whenever the `CrateCollector` receives a new `ScheduledQuota` to process, and passes that new quota.

```C#
UnityEvent<float> onItemsForCollectionChanged
```
Fired when an `ICollectable` is added to the collector's list for collection. Passes the total score of all items.

```C#
UnityEvent onCollectionPeriodStarted, onCollectionPeriodEnded
```
These fire when the collector switches from being able to collect crates.

```C#
UnityEvent<bool> onEvaluatedRequirement;
```
Fired when the collector evaluates the quota, passing whether this was a success or failure. This happens when the timer on the `CollectorScheduler` expires for the current quota.

## On CollectorScheduler

```C#
public UnityEvent SchedulerStarted, SchedulerEnded, SchedulerUpdated
```
Fires when the scheduler starts, ends, and switches quota, respectively. Note that either `SchedulerUpdated` and `SchedulerEnded` will immediately fire when `SchedulerStarted` fires - `SchedulerUpdated` when the first quota is assigned or `SchedulerEnded` if the provided `CollectionScheduleObject` has no schedule.

```C#
public Action<float> OnCollectorUpdate
```
Fired on each scheduler update call provided `isRunning == true`, passing the remaining time for the current quota. Events cannot be subscribed to this through the inspector. 