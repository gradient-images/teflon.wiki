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

### 2.1 - Installing Go

### 2.2 - Installing Teflon

### 2.3 - Configuring the Teflon Process

When the `teflon` process looks for configuration for *its own* behavior, it reads `TEFLONCONF` environment variable to get the location of the Teflon configuration directory. It is crucial to understand that configuration in the config dir *can not* alter the inner logic of *shows*. Shows are *self contained* and should behave the same wherever they are attached to a Teflon process. The config dir holds settings like how many CPUs to use, new show templates, shows that the process saw recently, etc.

Setting up a config dir for Teflon involves chosing a location for the config dir, initializing it and setting the TEFLONCONF environment variable to point to it.

First we create a playground directory where you can mess around with Teflon without any chance of destroying valuable data. For example you can make it in your home directory:

```shell
% cd
% mkdir TeflonPlayground
% cd TeflonPlayground
% pwd
/home/johndoe/TeflonPlayground
```

Note that we changed our working directory to the newly created one so our next command will run there. More often than not the results of executing a Teflon command can depend on the file-system location they are executed at. The following command will initialize a new config directory:

```shell
% teflon conf -I
% ls
% ls -a
. .. .teflonconf
```

## 3 - A Tour of Teflon