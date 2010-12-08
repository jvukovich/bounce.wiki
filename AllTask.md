# All Task

Can be used to create targets that are made up of several unrelated tasks.

    var allTasks = new All (task1, task2);

Building `allTasks` will build `task1` and `task2`.

Note that this doesn't necessarily mean that `task1` will be built before `task2` - there are no guarantees on the order in which these tasks will be executed. If `task1` genuinely depends on `task2`, then make an explicit dependency:

    task1.DependsOn = new [] {task2};
