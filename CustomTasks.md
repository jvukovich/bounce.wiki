# Custom Tasks

It's common to write custom tasks, so Bounce is designed to make it easy.

Bounce tasks have dependencies, not unlike other build systems; [[nant|http://nant.sourceforge.net/]], [[msbuild|http://msdn.microsoft.com/en-us/library/0k6kkbsd.aspx]], and [[rake|http://rake.rubyforge.org/]] all have this concept. Bounce however, allows tasks to act on the results their dependencies. In effect, tasks can be thought of functions that take arguments, making them much more reusable and composable.

Lets make a simple hello world task. Tasks have two methods, `Build()` and `Clean()`, this one just prints out a description for each:

    public class SimpleTask : Task {
        [Dependency]
        public Task<string> Description;

        public override void Build() {
            Console.WriteLine("Building {0}", Description.Value);
        }

        public override void Clean() {
            Console.WriteLine("Cleaning {0}", Description.Value);
        }
    }

And to invoke it, we need a Targets method:

    public class TargetBuilder {
        [Targets]
        public static object GetTargets() {
            return new {
                           Simple = new SimpleTask {Description = "our simple task"},
                       };
        }
    }

Let's build it:

	> bounce build Simple
	Building our simple task

The `Build` method gets called at build time, because we issued a `build` on the `bounce` command. If we issued a `clean`, we'd see the following:

	> bounce clean Simple
	Cleaning our simple task

## Dependencies

Let's examine how this task works. The `[Dependency]` part indicates that this task _depends_ on another task to provide the description. In this case, we're providing the description hard coded as a string. But things are rarely so simple, we may want to fetch this description from a configuration file, or read it from a command line argument.

With `[Dependency]` Bounce knows that it needs to build the Description dependency before SimpleTask. Without `[Dependency]`, it won't.

The `Description` is declared as a `Task<string>`. This is because it's a task to calculate the value of, in this case, the description. It's worth noting that the value may not be known until the dependency has been built, but it will be known when `SimpleTask`'s `Build` or `Clean` are invoked. Its essentially a future. This exposes, a tiny bit, the inner workings of Bounce. In fact, _all_ dependencies must implement the interface `ITask`, some dependencies represent simple values, like our `Description` and can be declared with `Task<>`, others represent complex artefacts, like web sites or source control repositories.

## IBounce

Bounce provides tasks with some help, in the form of an `IBounce` object. To get one of these, add an `IBounce` parameter to the `Build` or `Clean` overrides:

    public override void Build(IBounce bounce) {
        Console.WriteLine("Building {0}", Description.Value);
    }

    public override void Clean(IBounce bounce) {
        Console.WriteLine("Cleaning {0}", Description.Value);
    }

## Logging

To add log entries while executing a task, use the `IBounce.Log` property:

    public override void Build(IBounce bounce) {
        bounce.Log.Info("Building {0}", Description.Value);
    }

## Command Execution

To call a command line from within a task, use the `IBounce.ShellCommand` property.

    public override void Build(IBounce bounce) {
        bounce.ShellCommand.ExecuteAndExpectSuccess("cmd", "/c dir");
    }

## It's all just .Net

Your Bounce tasks are just .Net code! There's nothing stopping you calling .Net setup code common to your project's test or production code. For example, its not uncommon to write tasks that refresh test database schemas using the very same NHibernate mappings built for production code. No interop headaches makes for a refreshing change.