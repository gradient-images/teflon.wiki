## `teflon meta` - Managing Metadata

By default `teflon meta <target..>` prints the metadata belonging to the *target* files.

```
$ teflon meta .                     # prints the metadata of the current directory
$ teflon meta *.exr                 # prints the metadata of all the exr files in the current directory
$ teflon meta $SHOW/Sc_*/asset      # prints the metadata of all shot's asset directory (Reference Configuration)
```

### `teflon meta set` - Setting Metadata 

We can add new key value pairs to the metadata of one or more files with `teflon meta set -d key:value <target..>`. We can add multiple data entries by providing more`-d` flags or by giving a comma separated list to a `-d` flag.

```
$ teflon meta set -d scene:13 .                    # Sets the user metadata entry 'scene' to value '13' of '.' .
$ teflon meta set -d scene:13 -d shot:4 .          # Sets 'scene' to '13' and 'shot' to 4 of '.' .
$ teflon meta set -d scene:13,shot:4 .             # Same as above.
$ teflon meta set -d "author:Klgore Trout" *.exr   # Sets 'author' to 'Kilgore Trout' for all exr files in '.' .
```

## `teflon move` - Moving Files with Metadata

The `teflon move` command moves teflon objects from one place to another moving belonging metadata with them. It is also used to rename objects. The syntax and behavior is intentionally similar to the `mv` unix command.

```shell
teflon move file.exr ..      # Moves 'file.exr' to the parent directory.
```

As always Teflon will do everything to keep the system in a consistent state. These are the steps Teflon will do in order to achieve this:

1. Checks if the source is a file or directory. If it's a directory it will simply move it.
1. Checks if the file has a corresponding metadata file. If it does not, it will simply move it.
1. Checks if the destination dir has a `.teflon` dir. If not creates it.
1. Moves the metadata file into the `.teflon` dir in the destination folder.
1. Moves the file into the destination folder.

If any error occurs during these steps it rolls back the changes it made before.

## `teflon copy` - Copying Files with Metadata

Copying files with metadata done by the `teflon copy <source..> <destination>` command. It behaves almost exactly as the `cp` unix command, but if a corresponding metadata file is present it copies that too. 

* It checks beforehand if there is enough space on the target file-system. This check can be turned off.
* If the copy is interrupted it removes the partial copy. This cleanup can be turned off.

## `teflon ls` - Listing Files, Directories and Sequences: 

Like all basic file operation `teflon ls` also tries to stay as similar to the system's own `ls` as possible. The main difference is that Teflon's `ls` can handle file sequences as one entry, instead of listing all the files constituteing the sequence, and that it can display and sort objects based on the metadata belonging to the files.

