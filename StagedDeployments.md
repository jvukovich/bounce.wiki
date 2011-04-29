# Staged Deployments

Many organisations have a release team who are responsible for managing production environments. In these organisations developers first prepare a package, give it to this release team, who then deploy the software into the staging or production environments.

To make this easy, Bounce provides [StagedDeployTargetBuilder](https://github.com/refractalize/bounce/blob/remote_bounce_redux/Bounce.Framework/StagedDeployTargetBuilder.cs). In this, Bounce defines four stages to a deployment:

* `Package` - compiles and builds the package for release
* `PrepareDeploy` (optional) - prepares the package for deployment, run before InvokeRemoteDeploy and Deploy
* `InvokeRemoteDeploy` - remotely invokes Bounce on the host machine or machines
    This can be done with the `StagedDeployTarget` extension method `CopyToAndInvokeOnMachines`
* `Deploy` - makes the deployment on the host machine

The stages can be invoked using the Bounce parameter passed to the `StagedDeployTargetBuilder`, by convension called `stage`:

    bounce build WebSite /stage:package

The stage parameter can have the following values, and will invoke one or more stages in turn:

* `package` - invokes `Package`
* `invokeRemoteDeploy` - invokes `PrepareDeploy`, `InvokeRemoteDeploy`, which in turn should remotely invoke Bounce with `/stage:remoteDeploy`
* `remoteDeploy` - invokes `Deploy` only - really only invoked by InvokeRemoteDeploy
* `packageDeploy` - invokes `Package`, `PrepareDeploy` then `Deploy` all on the same machine (useful for dev testing)
* `deploy` - invokes `PrepareDeploy`, `Deploy`
* `packageInvokeRemoteDeploy` - invokes `Package`, `PrepareDeploy`, `InvokeRemoteDeploy`, which in turn should remotely invoke Bounce with `/stage:remoteDeploy`

Here's an example. It compiles a website into the package, under the directory `WebSite`. For Deployment, it copies the website from the package (again, from the sub directory `WebSite`) into the hosting location `c:\Sites` and installs the web site into IIS.

    [Targets]
    public static object GetTargets(IParameters parameters)
    {
        var stage = parameters.Default("stage", "packageDeploy");

        var solution = new VisualStudioSolution {SolutionPath = "Solution.sln"};

        var targets = new StagedDeployTargetBuilder(stage);
        var website = targets.CreateTarget("WebSite");

        website.Package = new Copy {
            FromPath = solution.Projects["WebSite"].ProjectDirectory,
            ToPath = new CleanDirectory {Path = "package"}.Path.SubPath("WebSite")
        }.ToPath;

        website.Deploy = package => new Iis7WebSite {
            Directory = new Copy {
                FromPath = package.SubPath("WebSite"),
                ToPath = @"C:\Sites\WebSite"
            }.ToPath,
            Name = "WebSite"
        };

        return targets.Targets;
    }

That's an easy example, but it won't do for remote deployment using tools such as [PsExec](http://technet.microsoft.com/en-us/sysinternals/bb897553). For that, you need to set the `InvokeRemoteDeploy` property. Here, we'll use the [`CopyToAndInvokeOnMachines`](https://github.com/refractalize/bounce/blob/remote_bounce_redux/Bounce.Framework/StagedDeployTargetExtensions.cs) extension method and implement the [`IRemoteBounceFactory`](https://github.com/refractalize/bounce/blob/remote_bounce_redux/Bounce.Framework/IRemoteBounceFactory.cs) interface:

    [Targets]
    public static object GetTargets(IParameters parameters)
    {
        var stage = parameters.Default("stage", "packageDeploy");

        var solution = new VisualStudioSolution {SolutionPath = "Solution.sln"};

        var machines = new[] {
            new DeployMachine {
                LocalPath = @"c:\Deployments",
                Machine = "liveserver1",
                RemotePath = @"\\liveserver1\Deployments"
            },
            new DeployMachine {
                LocalPath = @"c:\Deployments",
                Machine = "liveserver2",
                RemotePath = @"\\liveserver2\Deployments"
            }
        };

        var targets = new StagedDeployTargetBuilder(stage);
        var website = targets.CreateTarget("WebSite");

        website.Package = new Copy {
            FromPath = solution.Projects["WebSite"].ProjectDirectory,
            ToPath = new CleanDirectory {Path = "package"}.Path.SubPath("WebSite")
        }.ToPath;

        website.InvokeRemoteDeploy = website.CopyToAndInvokeOnMachines(machines, new PsExecBounceFactory());

        website.Deploy = package => new Iis7WebSite {
            Directory = new Copy {
                FromPath = package.SubPath("WebSite"),
                ToPath = @"C:\Sites\WebSite"
            }.ToPath,
            Name = "WebSite"
        };

        return targets.Targets;
    }
