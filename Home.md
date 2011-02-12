Bounce has the following tasks:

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

* Conditionally running tasks with [[IfTrue and IfFalse|ConditionalTasks]]

And of course, how to [[write custom tasks|CustomTasks]].