# Multi-Tasks

At some point, you may want to run several similar tasks at a time. This is often achieved with loops in normal programming languages. In Bounce, we use a more functional style, with `SelectTasks`.

For example, lets say we have several deployment environments, a dev box, systest, staging and live environments. We want the build script to deploy to all the web servers in the environment we specify on the command line, but, some environments have more web servers than others.

```csharp
    // environment: one of dev, systest, staging, live
    Future<string> env = parameters.Required<string>("env");

    Future<IEnumerable<string>> webSiteHosts = env.WhenBuilt((Func<string, IEnumerable<string>>) (e => {
        switch(e) {
            case "dev": return new[] {"localhost"};
            case "systest": return new[] {"systest"};
            case "staging": return new[] {"staging1", "staging2"};
            case "live": return new[] {"live1", "live2"};
            default: return new string [0];
        }
    }));

    var installedWebSites = webSiteHosts.SelectTasks(host => new Iis6WebSite {Machine = host, ...});
```

Using `SelectTasks` maps a list of input items, to a list of tasks. In this case, a list of web server names to a list of IIS website tasks.