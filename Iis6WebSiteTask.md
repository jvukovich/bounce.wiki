# Iis6WebSite Task

A task for creating IIS 6 Websites.

    var website = new Iis6WebSite {Name = "MyWebSite", Directory = @"c:\websites\mywebsite"};

## Defaults

By default, the website will run on port 80, with no AppPool, Basic and NTLM Authentication, and no script maps - so it won't be able to run frameworks like ASP.NET MVC.

## Bindings

`Bindings` is list of `Iis6WebSiteBinding` objects, each of which have a `Port`, `Hostname` and `IPAddress`. The website will be available on each of these combinations of port, hostname and IP address.

    website.Bindings = new[] {
                                 new Iis6WebSiteBinding {Hostname = "mywebsite.com"},
                                 new Iis6WebSiteBinding {IPAddress = IPAddress.Loopback, Port = 7010}
                             };

## Script Maps

Some web frameworks require script maps to be installed. For ASP.NET MVC, the script maps required come with Bounce:

    website.ScriptMapsToAdd = Iis6WebSite.MvcScriptMaps;

Adding others is easy if you know how to specify them:

    website.ScriptMapsToAdd = new[] {new Iis6ScriptMap {
                                                           AllVerbs = false, 
                                                           Executable = @"c:\website\scriptmaps\myscriptmap.dll", 
                                                           Extension = ".dat", 
                                                           IncludedVerbs = "GET,POST,DELETE", 
                                                           ScriptEngine = true, 
                                                           VerifyThatFileExists = false
                                                       }};

