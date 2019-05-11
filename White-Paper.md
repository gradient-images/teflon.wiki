# Teflon
#### File based digital post-production framework for cinematic productions.

**This document is under development. This document is here to promote discussion. If you have any questions feel free to come chat with us on [Gitter](https://gitter.im/teflon-ppp/community). If you have remarks, suggestions or ideas, please create an issue.**

This document has the following main sections:

1. [Introduction](#introduction)
1. [The Teflon File-System](#the-teflon-file-system)
1. [Metadata](#metadata)
1. [Prototypes](#prototypes)
1. [Sequences](#sequences)
1. [The Teflon Server](#the-teflon-server)
1. [Application Integrations](#application-integration)
1. [Commands](#commands)

## Abstract

This document discusses the general design and planned functionalities of the Teflon post-production framework. For information about how to use the system please see the [User Manual](user-manual) wiki.

**This document is under development. This document is here to promote discussion. If you have any questions feel free to come chat with us on [Gitter](https://gitter.im/teflon-ppp/community). If you have remarks, suggestions or ideas, please create an issue.**

This document has the following main sections:

1. [Introduction](#introduction)
1. [The Teflon File-System](#the-teflon-file-system)
1. [Metadata](#metadata)
1. [Prototypes](#prototypes)
1. [Sequences](#sequences)
1. [The Teflon Server](#the-teflon-server)
1. [Application Integrations](#application-integration)
1. [Commands](#commands)


## Introduction

Teflon's main goal is to provide a software tool that makes film and TV post-production easier and more effective. Teflon provides several basic functionalities that are working in concert to fulfill this goal:

* fast, reliable, consistent metadata facility
* file-system based automation 
* automated file sharing across departments
* command line and web interface for managing the system
* application integrations for comfortable workflows

From a less technical viewpoint it means roughly the following:

* automate everything that can be automated
* make file interchange between facilities easy and organized
* give continuous feedback about the progress of the post-production process 
* facilitate concurrent execution of both human and machine tasks
* hide tool and implementation specifics under unified interfaces

We try to implement these services by following some principal design rules:

* file-system based, self containing
* designed for high latency
* possible to configure for serving low latency
* reliability and predictability over speed
* simple, easy to learn, easy to integrate
* deterministic, results are reproductible at will
* distributed, zero-config p2p network
* free and open source

Teflon does not force any workflow on its users, instead it tries to provide useful primitives and tools to build automated workflows.


## The Teflon File-System

Teflon objects are files and directories on a file-system with metadata attached to them. In other words every object that Teflon knows about has a file or directory belonging to it somewhere in the file-system.

This is a conscious departure from the widely used approach that stores metadata in a relational database. While file-systems have some clear downsides comparing to databases, we still think that in our use case the benefits of this approach are greater than the disadvantages.

The main benefits of the file-system based design are:

* easy to integrate into existing file based pipelines
* fast for large objects
* project hierarchy is self containing, can be moved and archived with ease
* availability of a huge set of tools


## Metadata

Teflon's generic, format agnostic metadata facility is the single most important part of the system, because other services are relying heavily on metadata. Behavioral configuration of objects is defined in the metadata attached to the file or folder. For example, sharing a directory with another device is done by adding some metadata to the directory itself. Teflon monitors the file-system for changes and picks up actions that triggers a change in the state of the system and acts accordingly.

Here are the most important facts about the metadata facility:

* Both directories and files can have *Teflon metadata* attached to it.
* Metadata is stored in separate files from the base file, but in its close proximity. Copying a directory copies its metadata and metadata of all objects in it recursively.
* Copying single files with traditional `cp` **does not** copy metadata with the file. For copying single files the user should always use the `teflon copy` command.
* Some file formats support *embedded metadata* but that is **different** from Teflon metadata. The stored data may partially overlap, but embedded metadata is handled by totally different means.
* The metadata facility doesn't need a running Teflon server process. Reading metadata is lazily evaluated.
* The meta file is Protobuf message.

### Metadata Implementation

Teflon metadata is always stored in a directory called `.teflon`. Every directory that either has metadata, or any of its files has metadata has a `.teflon` dir. The directory's own metadata is stored in a file called `_` in it. For example `something/.teflon/_` stores metadata relating to the directory `something`. Files' metadata is stored in files with the same name it refers to with the `._` extension appended to it. So `frames/.teflon/0001.exr._` stores metadata about `frames/0001.exr`.

### Metadata Classes

There are three classes of Teflon metadata:

* **intrinsic**: Metadata that is maintained by the system and can not be modified by the user directly. For example the file size or the resolution of an image is *intrinsic*, because it only changes when the base file changes. These attributes are always managed by the system.
* **embedded**: Extra metadata contained in the base file itself by the file format's metadata facility. For example EXIF in an image file. When metadata is assembled these attributes are usually copied to the meta file by the system.
* **user**: Everything else that is defined by the user. *User* metadata defined with the same name as an *embedded* metadata entry enjoys higher precedence.

### Accessing Metadata

Wile the *server* can *cache* metadata in main memory for very fast lookups, getting and setting metadata **does not** depend on the *server* process. Accessing metadata happens independently from the server and is lazily evaluated, so any changes that happened to the file after the belonging *meta file* has been created will trigger the reevaluation of the intrinsic and embedded classes.

Accessing metadata of a file involves the following steps:

* Read file-system metadata (stat) of the base file.
* Read file-system metadata (stat) of the meta file.
* If meta file is newer than base file:
  * Read and evaluate meta from meta file.
* Else (if base is newer):
  * Calculate hash of base file.
  * If hash is the same as the one stored in meta:
    * Read and evaluate meta from meta file.
    * Make meta file newer than base.
  * Else (if hash is different):
    * Determine file type.
    * Call handler to determine intrinsics and embedded metadata.
    * Update meta file, keeping any user metadata already there.
    * Evaluate the newly accuired metadata.

### Metadata Evaluation

In Teflon metadata is hierarchical. Subdirectories and files inherit the metadata of the directory that contains them. To avoid pollution only fields with all capital names are inherited. Inherited values are always overridden by local metadata, possibly based on the inherited value.

We plan to use [Common Expression Language](https://github.com/google/cel-spec/blob/master/doc/intro.md) for expressions in metadata.


## Prototypes

Usually Teflon objects are created by copying a *prototype* to a *target* location. Prototypes are a simple yet powerful way to define reusable file-system structures and instantiating them. Since the system keeps track of the relation between prototypes and instances based on them, they also serve as a mean to handle objects together that belong together.

The path of the prototype gets stored in the new object's `Proto:` metadata entry and the instances of the prototype gets stored in a list defined on the protoype objecjt's `Instances:` metadata entry.

### Creating New Objects

New Teflon objects can be created with the `teflon new` command. The `new` command first looks for an appropriate *prototype* that can be used as a template for the object and then it copies it to the *target* location. Before and after copying the prototype it can optionally prepare and initialize the newly created object. The prototype can be explicitly set with the `-p` or `--proto` flag of the `new` command or can be automatically deduced from the target name.

The following example will look for a prototype called `Sc` and copy it under the name `Sc_15` in the current directory:

```
$ teflon new --proto Sc Sc_15
```

Prototype name deduction has three rules. The `new` command will first look for an exact match of the *target name*, then one based on the file extension, and lastly one based on the part of the target name before the first `_` character. So for example `teflon new My_Super_File.ext` it will first look for a prototype named `My_Super_File.ext`, if it can't find one for one named `.ext`, and if that also fails for one named `My`.

This means that the example above can be shortened to:

```
$ teflon new Sc_15
```

### Looking for Prototypes

Prototype lookup is location based, which means that Teflon will first look for prototypes in the target directory and if it doesn't find one in it's parent directory recursively, until it reaches the *show root*. Prototypes for a given directory are placed under the `.teflon/proto` directory in the regarded directory. Teflon will use the first prototype that's name matches, which means that prototypes defined *lower* in the file-system hierarchy have *higher* precedence.


## Sequences

Dealing with file sequences is a very common task during animation and effect production. Scenes, shots and takes are also numbered in a film, so it can be nice to express which scenes and/or files we want to address in an operation. Teflon's sequence notation addresses this problem, and we can use it everywhere throughout the system. The notation supports floating point numbers, negative numbers, stepping, open and closed sequences, and compound sequences. It is designed to be concise when there are no special needs, and expressive and flexible when there are.


## The Teflon Server

Teflon can run as a server process. The server process has several roles:

* It provides a web interface for system and project management, to review media files and to edit metadata.
* It watches the file-system for changes and executes contracts based on the changes.
* It monitors resources and distributes files and transformation jobs across the network.


## Application Integrations

Teflon works best with software that has strong file referencing capabilities. If a program can update referenced media files as they got overwritten, there is a good chance that you will be able to enhance your workflow with Teflon. On the other hand programs that lock files even when they only read it, will cause problems. 

While Teflon works on the file-system layer, its functionalities can be accessed through APIs it provides. By providing a Python API we make it fairly easy to integrate Teflon into today's leading post-production packages.


## Automation

Behavior of the system is always deterministic, carefully defined and documented. Teflon also makes extra efforts to not leave the system in an inconsistent state after an operation. 


## Commands

Teflon is implemented in Go as one executable called `teflon`. The `teflon` executable has several sub-commands for different tasks:

* `meta`: manipulate meta-data on objects
* `new`: create new Teflon objects from *templates*
* `move`: move files with meta-data
* `copy`: copy files with meta-data
* `remove`: remove files with meta-data
* `link`: link files with meta-data
* `list`: list objects and files
* `cook`: fulfill automation contracts
* `share`: start and stop file sharing between devices
* `transform`: run a *transformation* on a file
* `serve`: run Teflon as a server process
* `status`: examine of status of objects
* `log`: examine Teflon logs
* `version`: create and retrieve saved versions of objects
* `status`: prints information about the Teflon instance


## Configuration

A common Teflon workflow looks like the following:

1. Meta-data is assigned to media files by people
1. Files are processed automatically based on the meta-data
1. Processed files get transferred to facilities
1. Facilities transfer files back that they've been worked on
1. Files picked up, processed and metadata is updated *upstream* based on the new files
1. The cycle restarts

Usually a Teflon project is configured to have a *central server* with storage and compute capacity assigned to it. The central server is managed by the post-production supervisor. Different facilities connect to this central server through synchronized directories. Every facility has its own *in* and *out* directory, so they only see files needed for their particular work.

The supervisor's task is to set up *rules* about the post-production pipeline.
