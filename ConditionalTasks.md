# Conditional Tasks

Some tasks don't always need to be run, and for this Bounce allows tasks to be run or not based on some conditional value, using `IfTrue` and `IfFalse`.

For example, lets say we have a solution, some unit tests and some acceptance tests. You want to specify on the command line whether these tests are run or not.

```csharp
    var build = new VisualStudioSolution {};

    Future<bool> runUnitTests = parameters.Default("unitTests", true);
    var unitTests = new NUnitTests {};

    Future<bool> runAcceptanceTests = parameters.Default("acceptTests", true);
    var acceptanceTests = new NUnitTests {};

    var continuousIntegration = new All(
        build,
        runUnitTests.IfTrue(unitTests),
        runAcceptanceTests.IfTrue(acceptanceTests)
    );
```

Any `Future<bool>` can use the `IfTrue` and `IfFalse` extension methods. They both take an `ITask`, which, depending on the value of the condition will be executed or not.