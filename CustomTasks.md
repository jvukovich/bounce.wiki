# Custom Tasks

Writing custom tasks is very common and bounce is designed to make this easy.

Bounce tasks have dependencies, not unlike other build systems, [[nant|http://nant.sourceforge.net/]], [[msbuild|http://msdn.microsoft.com/en-us/library/0k6kkbsd.aspx]], and [[rake|http://rake.rubyforge.org/]] all have this concept. Bounce however, allows tasks act on the results their dependencies. In effect, tasks can be thought of functions that take arguments, making them much more reusable and composable.

Lets take a simple hello world task, that takes a persons name and says hi:

    public class SimpleTask : Task {
        [Dependency]
        public Future<string> Description;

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

And a the following command:

	> bounce build Simple
	Building our simple task

Lets examine what we did. The `Build` method gets called at build time, because we issued a `build` on the `bounce` command. If we issued a `clean`, we'd see the following:

	> bounce clean Simple
	Cleaning our simple task

The `[Dependency]` part indicates that this task _depends_ on another task that will provide the description. In this case, we're providing the description hard coded as a string. But we may want to provide this on the command line, or read it from a configuration file in another custom task. With `[Dependency]` Bounce knows that it needs to build the Description dependency before SimpleTask, without `[Dependency]`, it won't.

`Description` is a `Future<string>` because its value may not be known until the `Build` or `Clean` are invoked. Its _future_ value is a string.
