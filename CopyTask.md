# Copy Task

The copy task can be used to copy files or directories.

```csharp
    var copiedDirectory = new Copy {
        FromPath = @"c:\from_path",
        ToPath = @"c:\to_path"
    };
```

## Depending on a Copy

To have a task wait for the copy operation to complete, simply depend on the `ToPath` of the copy.

```csharp
    var copiedDirectory = new Copy {
        FromPath = @"c:\development\websites\mywebsite",
        ToPath = @"c:\websites\mywebsite"
    };
    var webSite = new Iis6WebSite {
        Directory = copiedDirectory.ToPath,
        ...
    };
```

## Excludes and Includes

A copy can be setup to exclude certain paths too:

```csharp
    var copiedDirectory = new Copy {
        FromPath = @"c:\from_path",
        ToPath = @"c:\to_path",
        Excludes = new [] {@"**\.svn\\\\"}
    };
```

This will exclude any .svn directories in c:\from_path, or any of its subdirectories.

You can use the `Includes` to override the `Excludes`, for example:

```csharp
    var copiedDirectory = new Copy {
        FromPath = @"c:\from_path",
        ToPath = @"c:\to_path",
        Excludes = new [] {@"**\*.txt"},
        Includes = new [] {@"subdir\notes.txt"}
    };
```

This will exclude all .txt files, but include the one at `c:\from_path\subdir\notes.txt`.

`Includes` and `Excludes` are any number of glob patterns which follow these rules:

* `*` matches any number of characters, except `\` characters delimiting directories.
* `**` matches any number of characters, including `\` characters delimiting directories.
* `?` matches any one character, except `\` characters.
* A path with a trailing slash `\`, will match any subfiles or subdirectories.
