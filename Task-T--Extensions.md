## ITask.WhenBuilt

`ITask.WhenBuilt()` returns a new Task<T> that is dependent on the task, who's value is the result of a lambda. In this example, we create a Task<string>, who's value will be `c:\deployments` and is dependent on both `task1` and `task2`:

    Task<string> localDirectory = new All (task1, task2).WhenBuilt(() => "c:\deployments");

By the time the lambda is executed, `task1` and `task2` will have been executed, so if they're `Task<T>` you can access their `.Value` property:

    Task<string> environmentConfig = new All (binaryPath, envConfigName)
        .WhenBuilt(() => binaryPath.Value + "." + envConfigName.Value + ".config");

## Task\<T\>.WhenBuilt

Returns a `Task<T>` that evaluates and returns `value`, but is dependent on `path`. So you could access `path.Value` in the lambda if you wanted. Or, because this is often the case:

    var parentPath = path.WhenBuilt(p => Path.GetDirectoryName(p));

This is similar to the first `WhenBuilt`, except it passes the evaluated `path.Value` to the lambda.

## Task\<string\>.SubPath

    var subPath = path.SubPath("SubPath");

Working with paths is a common use case in build scripts, so `.SubPath()` is basically equivalent to:

    var subPath = path.WhenBuilt(p => Path.Combine(p, "SubPath"));

## Task\<T\>.WithDependencyOn

    var c = a.WithDependencyOn(b);

This returns a copy of `a` that has the same value, but depends on `b`. Note: the task `a` is unchanged here, only `c` is dependent upon `b` (and, crucially `a` too) so just doing this won't work:

    a.WithDependencyOn(b);

    var dependsOnA = a;
