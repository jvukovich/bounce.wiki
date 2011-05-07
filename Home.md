# Tasks

Bounce has the following built in tasks:

* [[All|AllTask]] - one task to depend on several other tasks
* CleanDirectory - creates a new empty directory in which to place output files
* [[Copy|CopyTask]] - makes a copy of a file or directory
* GitCheckout - makes a git checkout from a repo URL
* GitTag - tags the current commit in a git checkout
* [[Iis6WebSite|Iis6WebSiteTask]] - creates an IIS 6 website
* Iis6AppPool - creates an IIS 6 app pool
* Iis7WebSite - creates an IIS 7 website
* MqmqQueue - creates an MSMQ Queue
* NUnitTests - runs NUnit for Test DLLs
* VisualStudioSolution - builds a VisualStudio solution
* WindowsService - creates a Windows Service on a given machine
* ZipFile - creates a zip file from directory contents

## Custom Tasks
How to [[write custom tasks|CustomTasks]].

## Command Line

Bounce has the following synopsis:

For building:

    bounce build Target1 Target2 ...
    bounce Target1 Target2 ...

For cleaning:

    bounce clean Target1 Target2 ...

Parameters take the form: `/parameterName:value` or `/parameterName value`.

Built-in parameters:

* `loglevel`: the level of logging, one of `error` `warning` `info` `debug`, default: `info`
* `logformat`: the output format of the log, one of `default` `teamcity`, default: `default`
* `command-output`: if `true`, shows all output of sub commands, default: `false`
* `logfile`: name of a file to write all logs (including errors), default: standard out & standard error.

## Writing Build Scripts

Build scripts in Bounce are written into a static method that returns a list of targets. Those targets can be built or cleaned from the command line. The static method is identified by Bounce because it has the `[Bounce.Framework.Targets]` attribute.

    public class BounceTargets {
        [Targets]
        public static object Targets () {
            return ...;
        }
    }

The method can return an anonymous object, with the field names being the target names and the field values being the tasks.

    return {
        WebSite = new Iis7WebSite { ... },
        Tests = new NUnitTests { ... },
    };

The method can also return an `IDictionary<string, ITask>`, with an entry for each target, the key being the target's name, the value being the task to build for that target. 

    Dictionary<string, ITask> targets = new Dictionary<string, ITask> ();
    targets["WebSite"] = new Iis7WebSite { ... };
    targets["Tests"] = new NUnitTests { ... };
    return targets;

The `IDictionary` form allows targets to be built up dynamically.

The `[Targets]` method itself just builds up the dependency graph of tasks. It doesn't actually execute the tasks - with this in mind, you can imagine a Bounce script having two distinct phases: building the graph and invoking it. When building the graph, you won't have direct access to any values of the tasks, they will only be present when the graph is invoked. For example, the following code will _not_ work:

    Task<string> somePath = ...;
    Console.WriteLine(somePath.Value);

This is because the value of `somePath` isn't available until the graph is invoked. And more to the point, the value of `somePath` won't actually be evaluated unless it is depended upon by a target that is being built or cleaned. Its important to remember that all tasks are lazily invoked, that is, they won't be invoked unless a target actually depends on them. Instead of using `Console.WriteLine` we can use the `LogDebug` extension method:

    Task<string> somePath = ...;
    Task<string> loggedSomePath = somePath.LogDebug("some path");

This returns a new task that, when invoked simply logs the value of itself. It too must be depended upon to be invoked.

## ITask & Task\<T\> Extensions

There are plenty of extension methods to `ITask` and `Task<T>` that you can use to help you write build scripts, they're all listed [[here|TaskExtensionMethods]].

## Multi-Stage Deployments

For organisations that have a release team, the development team will need to build a release package that is invoked by the release team to get onto staging or production environments. See [[Staged Deployments|StagedDeployments]] for details.

## Building the Targets.dll

A notorious chicken and egg problem: `Targets.dll` is built from source code in your Visual Studio solution, but what builds the Visual Studio solution? If `Targets.dll` is the "build script", should you check it into source control?

To answer those questions, Bounce can execute a script to build the build script. The script is called `Bounce\beforebounce.*`, usually a `.bat` file will do. This batch file will run MSBuild just enough to deliver the `Targets.dll`, which can do the rest of the build or deployment.

This means that you only need to check in the `beforebounce.*` script. On your build server, just invoke Bounce normally, specifying the usual targets and parameters.

## TeamCity Integration

Bounce supports TeamCity. And if you're running NUnit tests in your Bounce script, it will export them so they'll be picked up by TeamCity.

To get Bounce to run in TeamCity, follow these steps:

1. Go to the "Build Runner" tab of the TeamCity project.
2. Select the "Command Line" build runner.
3. Enter the path to `bounce.exe` in the "Command executable" field.
4. Enter the Bounce arguments to build your targets, but also specify `/logformat:teamcity`. This will give TeamCity all the information it needs to report your builds progress and status.

(You won't need to select an option for "Import data from XML", this is all handled by the TeamCity log formatter.)

## Environment Configuration

Often builds will contain an `env` parameter that tells the build script which environment to deploy its targets. The parameter will be used to select the machines and settings that will be used in the deployment. But the proliferation of settings for each environment can quickly become unwieldy - so Bounce provides the `Builder<T>` class to help. [[Here's how|ConfigBuilder]].
