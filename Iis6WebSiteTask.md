# Iis6WebSite Task

A task for creating IIS 6 Websites.

    var website = new Iis6WebSite {Name = "MyWebSite", Directory = @"c:\websites\mywebsite"};

## Defaults

By default, the website will run on port 80, with no AppPool, Basic and NTLM Authentication,
and no script maps.

## Bindings

`Bindings` is list of `Iis6WebSiteBinding` objects, each of which have a `Port`, `Hostname` and `IPAddress`. The website will be available on each of these combinations of port, hostname and IP address.

    website.Bindings = new[] {
                                 new Iis6WebSiteBinding {Hostname = "mywebsite.com"},
                                 new Iis6WebSiteBinding {IPAddress = IPAddress.Loopback, Port = 7010}
                             };

## Script Maps

Some web frameworks require script maps to be installed. The script maps for ASP.NET MVC are defined as a static, so they're easy:

    website.ScriptMapsToAdd = Iis6WebSite.MvcScriptMaps;

To add others:

    website.ScriptMapsToAdd = new[] {new Iis6ScriptMap {
                                                           AllVerbs = false, 
                                                           Executable = @"c:\website\scriptmaps\myscriptmap.dll", 
                                                           Extension = ".dat", 
                                                           IncludedVerbs = "GET,POST,DELETE", 
                                                           ScriptEngine = true, 
                                                           VerifyThatFileExists = false
                                                       }};

## App Pools

An [[app pool|AppPoolTask]] can be specified for the website:

    website.AppPool = new Iis6AppPool {Name = "MyAppPool"};

The app pool is a task itself, and will be built and cleaned with the rest of the tasks.

## Authentication

Websites can be created with the usual IIS authentication modes, found in the Iis6Authentication enum.

    website.Authentication = new[] {Iis6Authentication.NTLM, Iis6Authentication.Anonymous};

## Creating the website stopped

By default the website is started after it's created, to leave it stopped:

    website.Started = false;
