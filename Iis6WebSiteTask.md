# Iis6WebSite Task

A task for creating IIS 6 Websites.

    var website = new Iis6WebSite {Name = "MyWebSite", Directory = @"c:\websites\mywebsite"};

By default, this creates a website on port 80, with no AppPool, Basic and NTLM Authentication, and no script maps - so it won't be able to run frameworks like ASP.NET MVC.

## Bindings

`Bindings` is list of `Iis6WebSiteBinding` objects, each of which have a `Port`, `Hostname` and `IPAddress`. The website will be available on each of these combinations of port, hostname and IP address.

    website.Bindings = new[] {
                                 new Iis6WebSiteBinding {Hostname = "mywebsite.com"},
                                 new Iis6WebSiteBinding {IPAddress = IPAddress.Loopback, Port = 7010}
                             };

