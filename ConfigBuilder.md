# Configuration Management

The `Builder<T>` is an implementation of the builder pattern, only its stateless. This turns out to be a useful property for a builder to have, especially when you're building several very similar objects.

But first, here's how we might use it. We have a web site configuration object:

    class WebSiteConfig {
        public string Name;
        public string HostName;
        public string Machine;
    }

And to use the builder, we instantiate it like this:

    var webSite = new Builder<WebSiteConfig>();

This gives a `WebSiteConfig` builder, but we need some methods to set properties on the `WebSiteConfig`, we do that by writing extension methods on `Builder<WebSiteConfig>`:

    static class WebSiteConfigBuilderExtensions {
        public static IBuilder<WebSiteConfig> WithName(this IBuilder<WebSiteConfig> b, string name) {
            return b.With(w => w.Name = name);
        }

        public static IBuilder<WebSiteConfig> WithHostName(this IBuilder<WebSiteConfig> b, string hostName) {
            return b.With(w => w.HostName = hostName);
        }

        public static IBuilder<WebSiteConfig> OnMachine(this IBuilder<WebSiteConfig> b, string machine) {
            return b.With(w => w.Machine = machine);
        }
    }

So we can start using it like this:

    var webSite = new Builder<WebSiteConfig>().WithName("MyWebSite").WithHostName("mywebsite.com");
    var stagingWebSite = webSite.WithHostName("mywebsitestaging.com").OnMachine("stage");
    var liveWebSite = webSite.OnMachine("live");
    ...

How is it stateless? Notice how `webSite` is reused for both the live and staging websites. `webSite` can be reused, each time with different settings applied to it _without_ affecting the properties of `webSite` itself. Each time a property is set on it using the `With(Action<T>)` method, it returns a new builder that will apply that setting, the original builder is untouched. This style of builder allows us to build up common settings once, and progressively override them to build up the many combinations that we'll need for each environment.
