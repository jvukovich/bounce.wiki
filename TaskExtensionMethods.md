# Task Extension Methods

## ITask.WhenBuilt

`ITask.WhenBuilt()` returns a new `Task<T>` that is dependent on the task, who's value is the result of a lambda. In this example, we create a Task<string>, who's value will be `c:\deployments` and is dependent on both `task1` and `task2`:

    Task<string> localDirectory = new All (task1, task2).WhenBuilt(() => "c:\deployments");

By the time the lambda is executed, `task1` and `task2` will have been executed, so if they're `Task<T>` you can access their `.Value` property:

    Task<string> environmentConfig = new All (binaryPath, envConfigName)
        .WhenBuilt(() => binaryPath.Value + "." + envConfigName.Value + ".config");

## Task\<T\>.WhenBuilt

For `Task<T>`, like the ITask.WhenBuilt but the `.Value` of the `Task<T>` is passed into the lambda.

    Task<string> config = binaryPath.WhenBuilt(path => path + ".config");

Which is equivalent to:

    Task<string> config = binaryPath.WhenBuilt(() => binaryPath.Value + ".config");

## Task\<string\>.SubPath

Since dealing with file system paths is such a common use case in build scripts, we have `.SubPath`:

    var subPath = path.SubPath("SubPath");

Is equivalent to:

    var subPath = path.WhenBuilt(p => Path.Combine(p, "SubPath"));

## Task\<T\>.WithDependencyOn

Often you'll have a task that you want to make dependent on another task, this can be done with `.WithDependencyOn`:

    Task<string> a = ...;
    ITask b = ...;
    Task<string> c = a.WithDependencyOn(b);

This returns a copy of `a` that has the same value, but depends on `b`. Note: the task `a` is unchanged here, only `c` is dependent upon `b` (and, crucially `a` too) so just doing this won't work:

    a.WithDependencyOn(b);

    var dependsOnA = a;

## Task\<IEnumerable\<T\>\>.SelectTasks

Map an array of `Task<T>` into an array of tasks.

    Task<string> sourceDirectory = ...;
    Task<IEnumerable<string>> destinationDirectories = ...;
    