# Teflon User Manual
Keep it under your pillow.

**This document is under heavy development.** If you have any questions feel free to come chat with us on [Gitter](https://gitter.im/teflon-ppp/community). If you have remarks, suggestions or ideas, please create an issue.

## 1 - Introduction

This user manual can help you install, configure and mess around with the available functions of Teflon. The system comes with a [Reference Configuration](https://github.com/gradient-images/teflon-reference-config) that can be downloaded and used for experimenting. Sometimes we will use this reference configuration to demonstrate complex behaviors.

Currently we develop and test Teflon only on **Linux**, as Linux is our own production OS choice. Since **macOS** is follows basic Unix standards enough, Teflon should under it flawlessly. On **Windows** your only possibility is to try running Teflon under Windows Subsystem for Linux, but we did not try that yet.

### 1.1 - Conventions in this Document

For the sake of clarity of our examples, we will always use the long form of the command line flags. It's up to the user to find out the short version by using `teflon <command> --help`.

All examples are for Unix-like systems. Examples starting with `%` are complete, executable shell commands that can be pasted and tried in a terminal. The `%` is not part of the command, it represents only the prompt, so *don't copy* it!

## 2 - Installation

## 3 - Configuring the Teflon Process

When the `teflon` process looks for configuration information regarding *its own* behavior it reads the location of the configuration directory from the `TEFLONCONF` environment variable. It is crucial to understand that configuration in the config dir *can not* alter the inner logic of *shows*, since shows are *self contained* and should behave the same wherever they are attached to a Teflon process, they must contain their own configuration. The config dir holds settings like how many CPUs to use, new show templates, shows that the process saw recently, etc.

Setting up a config dir for Teflon involves chosing a location for the config dir, initializing it and setting the TEFLONCONF environment variable to point to it.

First we create a playground directory where you can mess around with Teflon without any chance of destroying something valuable. For example let's make it in out home directory:

```shell
% cd
% mkdir TeflonPlayground
% cd TeflonPlayground
```

Note that we also `cd`ed into it, making it our working directory. 

For the sake of this manual let's make a directory

### `teflon meta` - Managing Metadata

```shell
SYNOPSIS: teflon meta target [target...]
```

Without any subcommand `teflon meta <target>` prints the metadata defined for *target*.

```shell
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

### `teflon new` - Creates New Teflon Objects from Prototypes

```shell
SYNOPSIS: teflon new [-p <proto>] target [targets...]
```

The `teflon new` command creates a Teflon object based on a *prototype*. It *target* already exists the command will abort. If an explicit prototype is not defined with the `-p` or `--proto` flag, Teflon will infer the prototype from the filename.

Prototypes are stored and looked for in the *show's* *proto directory*. In the *Reference Configuration* it is at `$SHOW/asset/proto`. The exact location is defined in the show direcory's metadata, under the `PROTO_DIR` key.  

There are two rules for *type inference* based on the target's name. First the target name gets split before the first underscore character, and the first part is looked up in the proto directory. If there is no underscores in the target name than the whole name gets matched. For example `teflon new Sc_1` will look for a proto named `Sc`, while `teflon new camera` will look for a proto named `camera`.

### `teflon show` - Prints Show Metadata

```shell
SYNOPSIS: `teflon show [target]
```

The `teflon show` command prints the metadata belonging to the show the *target* belongs to. If *target* is omitted the current directory is considered as the target.

### `teflon show new` - Creates New Shows from Show Prototypes

```shell
SYNOPSIS: teflon show new [-p <proto>] target [targets...]
```

The `teflon show new` command creates new shows from a *show prototype*. If *target* already exists the command will abort. *Show prototypes* are stored in the *Teflon root* directory, under `.teflon_root/show_proto`. If no explicit prototype is selected with the `-p` flag Teflon will use the prototype named `Default`.