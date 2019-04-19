This document discusses the design, planned functionalities and usage patterns of Teflon. Planning of actual software development is based on this document.

**This document is under development. If you have questions come chat with us on [Gitter](https://gitter.im/teflon-ppp/community). If you have remarks, suggestions or ideas, please create an issue.**

This document has the following main sections:

1. [Introduction](#introduction)
1. [The Teflon File-System](#the-teflon-file-system)
1. [Metadata](#metadata)
1. [Teflon Types](#teflon-types)
1. [Sequences](#sequences)
1. [The Teflon Server](#the-teflon-server)
1. [Application Integrations](#application-integration)
1. [Commands](#commands)


## Introduction

Teflon's main goal is to provide an software system that makes film and TV post-production easier and more effective. Teflon provides several basic functionalities that are working in concert to fulfill its goals:

* fast, reliable, consistent metadata facility
* command line and web interface for managing the system
* file-system based automation 
* automated file sharing across devices and post-production houses
* transparent distribution of resources across devices

From a less technical viewpoint it means roughly the following:

* automate everything that can be automated
* make file interchange between facilities easy and organized
* give continuous feedback about the progress of the post-production process 
* facilitate concurrent execution of both human and machine tasks
* hide tool and implementation specifics under unified interfaces

We try to implement these services by following some principal design rules:

* designed for high latency
* configured to serve low latency
* reliability and predictability over speed
* simple, easy to learn, easy to integrate
* deterministic, results are reproductible at will
* file-system based, self containing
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

Teflon metadata is always stored in a directory called `.teflon`. Every directory that either has metadata, or any of its files has metadata has a `.teflon` dir. The directory's own metadata is stored in a file called `_` in it. For example `something/.teflon/_` stores metadata relating to the directory `something`. Files' metadata is stored in files with the same name it refers to with the `._` extension appended to it. So `frames/.teflon/0001.exr._` stores metadata about `frames/0001.exr`.

There are three classes of Teflon metadata:

* intrinsic
* embedded
* user

**Intrinsic** metadata is maintained by the system and can not be modified by the user directly. For example resolution of an image is *intrinsic*, because it only changes when the base file changes. These attributes are always managed by the system.

**Embedded** metadata is the extra metadata contained in the base file itself by the file format's metadata facility. When metadata is assembled these attributes are usually copied to the meta file by the system.

**User** metadata is everything that the user attaches to the base file. By default when a file's metadata gets read, *user* metadata overrides *file* metadata.

#### Accessing Metadata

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

#### Metadata Evaluation

In Teflon metadata is hierarchical. Subdirectories and files inherit the metadata of the directory that contains them. To avoid pollution only fields with all capital names are inherited. Inherited values are always overridden by local metadata, possibly based on the inherited value.

We plan to use [Common Expression Language](https://github.com/google/cel-spec/blob/master/doc/intro.md) for expressions in metadata.


## Teflon Types

All Teflon objects have a *Teflon type* or just *type* in short. Types are a simple mean to handle objects that belongs together or share some fundamental properties or roles. The type is stored under the `Type:` metadata entry. If the `Type:` key is not defined or there is not metadata associated with the the file we say that the file has *no Teflon type*.

Please note the *Teflon type* is different from the *file type* which is an intrinsic property of a given file. 

### New Objects from Prototypes

New Teflon objects can be created by the `teflon new` command. The `new` command first looks for an appropriate *prototype* that can be used as a template for the object and copies it to the *target* location. After copying the prototype the program can optionally initialize the newly created object. The prototype can be explicitly set with the `-p` or `--proto` flag or can be automatically deduced from the target's name.

The following example will look for a prototype named `Sc` and copy it under the name `Scene_15` in the current directory:

```
$ teflon new --proto Sc Sc_15
```

Prototype deduction from the target name has three rules. The `new` command will first look for an exact match of the target, then one based on the file extension, and at last one based on part of the target name before the first `_` character. So for example `teflon new My_Super_File.ext` it will first look for a prototype named `My_Super_File.ext`, if it can not find one next it will try to find a prototype named `.ext` and if that also fails it will look for one with the name `My`.

This means that the example above can be shortened to:

```
$ teflon new Sc_15
```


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


### Measurements and transformations

We strongly distinguish between *measurements* and *transformations*. Measurements are *data* obtained by a mean that can not be reproduced for some reason. For example files produced by a camera or audio recording device are measurements. On the other hand transformations produce objects, that can be reproduced if the transformation's *dependencies* are available and the system has the resources to process them. This distinction makes reasoning over access permissions and other administrative decisions much easier.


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
