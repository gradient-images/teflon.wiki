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

Currently the only way to install Teflon is to compile it from source, but since it is written in Go, it is very easy and straightforward.


### 2.1 - Installing Go

First you have to create a working Go environment by following the steps in the appropriate section of the [Getting Started](https://golang.org/doc/install) document for your chosen operating system. If you are on Linux, there is a high chance that your Linux distribution already has an up-to-date package of Go. For example on Arch Linux you only need to run `% pacman -Syu go` in order to get a working Go installation. Please set the GOPATH environment variable and add `$GOPATH/bin` to your PATH.


### 2.2 - Installing Teflon

After you have a working Go installation you simply run `go install github.com/gradient-images/teflon/teflon` in a terminal. That will download, compile and install Teflon to your system. Mind the two `teflon` dirs at the end of the path string. The first `teflon` points to the package that implements the API, while `teflon/teflon` is the command line tool what you want to install.

If you did not add `$GOPATH/bin` to your `PATH` environment variable after installing Go, please do it now, because `go install` will put the executable there by default.

Test your installation by running `teflon` without any arguments in a terminal. If you see a help message about Teflon's basic usage, you are good to go.


### 2.3 - Seting Up a playground for the Tour

The next chapter will be a walk through all the main failities of Teflon. We will create, populate, modify and delete *shows* and for this we will need a directory that will act as a playground for us. In the next example we will create it in a user's home dir, but you can choose any other location, that seems appropriate.

```shell
% cd
% mkdir TeflonTour
```


### 2.4 - Setting Up the Config Dir

Now let's create a new empty configuration directory:

```shell
% cd TeflonTour
% teflon conf --init --empty
```

This command will create an _empty_ config dir. The config dir is empty in the sense that there is only an empty show *prototype* and nothing else. Now set the TEFLONCONF enironment variable so that it points to the newly created conf dir.

```shell
% export TEFLONCONF=/home/mate/TeflonTour/.teflonconf
```

From now on the `teflon` process will use this as its config dir. If you want your terminal to set this variable during start-up, insert the same line into your `.bashrc` or `.zshrc` file.


## 3 - A Tour of Teflon

Now that you followed the instructions in the preceding chapter, you can start playing around with Teflon. This tour will guide you through Teflon's basic functionalities and usage patterns. 

### 3.1 - Creating a New Show