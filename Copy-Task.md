The copy task can be used to copy files or directories.

    var copiedDirectory = new Copy { FromPath = @"c:\from_path", ToPath = @"c:\to_path" };

It can be setup to exclude certain paths too:

    var copiedDirectory = new Copy {
        FromPath = @"c:\from_path",
        ToPath = @"c:\to_path",
        Excludes = new [] {@"**\.svn\"}
    };

This will exclude any .svn directories in c:\from_path, or any of its subdirectories.

You can use the `Includes` to override the `Excludes`, for example:

    var copiedDirectory = new Copy {
        FromPath = @"c:\from_path",
        ToPath = @"c:\to_path",
        Excludes = new [] {@"**\*.txt"},
        Includes = new [] {@"subdir\notes.txt"}
    };

This will exclude all .txt files, but include the one at `c:\from_path\subdir\notes.txt`.