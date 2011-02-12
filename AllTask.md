# All Task

Can be used to create a virtual task that depends on several other tasks.

```csharp
    var allTasks = new All (task1, task2);
```

Building `allTasks` will build `task1` and `task2`.

Note that this doesn't necessarily mean that `task1` will be built before `task2` - there are no guarantees on the order in which these tasks will be executed. If `task1` genuinely depends on `task2`, then make an explicit dependency:

```csharp
    task1.DependsOn = new [] {task2};
```