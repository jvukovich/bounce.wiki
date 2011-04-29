`Task<T>` has some special extension methods that can make them easier to work with.

    Task<string> path = ...;

    var someValue = path.WhenBuilt(() => someValue);

This creates a Task<T> that returns `someValue` _after_ `path` has been built.

    var subPath = path.WhenBuilt(p => Path.Combine(p, "SubPath"));

This is similar to the first `WhenBuilt`, except it passes the value of `path` to the lambda. And actually, this expression is used so often in build scrips that it has its own extension:

    var subPath = path.SubPath("SubPath");

For dependencies

    var c = a.WithDependencyOn(b);

This returns a copy of `a` that depends on `b`. (`a` and `c` are _not_ the same here.)