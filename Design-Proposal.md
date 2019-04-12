This document discusses the design, planned functionalities and usage patterns of Teflon. Planning of actual software development is based on this document.

**This document is under development. If you have questions come chat with us on [Gitter](https://gitter.im/teflon-ppp/community). If you have remarks, suggestions or ideas, please create an issue.**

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

## Design Principles

### File-System Based

We call Teflon a *file-system level automation framework* because it both works on files and stores its configuration in files. This is a conscious departure from the most widely used approach that stores metadata in a relational database. While file-systems have some clear downsides comparing to databases, we still think that in our use case the benefits of this approach are greater than the disadvantages.

The main benefits of the file-system based design are:

* easy to integrate into existing file based pipelines
* fastest for large objects
* project hierarchy is self containing, can be moved and archived with ease
* huge and diverse set of tools

We also see promising mitigation paths to overcome the drawbacks. For example using modern file-systems, tooling, content addressing, lazy evaluation, caching, etc. Generally speaking the user *should not feel* the drawbacks of the design during normal daily use.

### Metadata

Teflon's generic, format agnostic metadata facility is the single most important part of the system, because other services are relying heavily on metadata, since configuration (logic) is stored here. For example, sharing a directory with another device is done by adding some metadata to the directory itself. Teflon monitors the file-system for changes and picks up actions that triggers a change in the state of the system.

Here are some of the most important basic facts about the metadata facility:

* Both directories and files can have *Teflon metadata* attached to it.
* Metadata is stored in separate files from the base file, but in its close proximity, thus copying a directory copies its metadata with it.
* Some file formats support *embedded metadata* but that is different from Teflon metadata.
* Embedded metadata can be copied to Teflon metadata. Rules can be defined to manage changes
* The metadata facility doesn't need a running Teflon server process. Reading metadata is lazily evaluated.
* Reading metadata *always* checks if the metadata file is newer than the file it refers to.
* A hash of the base file is *always* stored in Teflon metadata.
* Reading metadata **only** opens the file if it's newer than the metadata file, or if the metadata file doesn't exist.
* If base the base file is newer than the *meta file*, the hash gets recalculated and embedded metadata only updates if new hash differs from the old.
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


### Sequences

Dealing with file sequences is a very common task during animation and effect production. Scenes, shots and takes are also numbered in a film, so it can be nice to express which scenes and/or files we want to address in an operation. Teflon's sequence notation addresses this problem, and we can use it everywhere throughout the system. The notation supports floating point numbers, negative numbers, stepping, open and closed sequences, and compound sequences. It is designed to be concise when there are no special needs, and expressive and flexible when there are.

### Teflon Server

Teflon can run as a server process. The server process has several roles:

* It provides a web interface for system and project management, to review media files and to edit metadata.
* It watches the file-system for changes and executes contracts based on the changes.
* It monitors resources and distributes files and transformation jobs across the network.

### Application integration

Teflon works best with software that has strong file referencing capabilities. If a program can update referenced media files as they got overwritten, there is a good chance that you will be able to enhance your workflow with Teflon. On the other hand programs that lock files even when they only read it, will cause problems. 

While Teflon works on the file-system layer, its functionalities can be accessed through APIs it provides. By providing a Python API we make it fairly easy to integrate Teflon into today's leading post-production packages.

### Behavioral contracts

Behavior of the system is always deterministic, carefully defined and documented. Teflon also makes extra efforts to not leave the system in an inconsistent state after an operation. 

### Measurements and transformations

We strongly distinguish between *measurements* and *transformations*. Measurements are *data* obtained by a mean that can not be reproduced for some reason. For example files produced by a camera or audio recording device are measurements. On the other hand transformations produce objects, that can be reproduced if the transformation's *dependencies* are available and the system has the resources to process them. This distinction makes reasoning over access permissions and other administrative decisions much easier.

### One executable written in Go

Teflon is written in Go and it's distributed in the form of a single statically linked executable. This makes platform independent deployment the easiest we can think of.

### Open Source

Teflon is open source software. Instead of selling licenses, Gradient Images generate revenue by providing professional services for facilities and productions willing to enhance their post-production wrokflow.

### Intended for professional work

Teflon should be able to serve VFX heavy feature length movies. It also tries to reach and maintain the best performance/safety compromise possible. We also see that a significant number of pipelines simply *can not* circumvent proprietary software. We go great length to provide integration and testing of inevitable proprietary tools.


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


## Teflon and the File-System

Teflon is file-system oriented: it *processes* files, *transfers* files and it *manages metadata* of *files*. The fact that there is **no** database server that holds the system together is more than an implementation detail. There are several reasons why we choose this design. This section explains the reasoning behind this decision.

### The problems with databases

Databases can search in metadata quickly, but slow in serving large binary objects. Digital post-production *is* about large binary files and the *best* practically achievable performance, so we can not afford to store media files as blobs in a database. Because of this if we would store metadata in a database, we would have to have a file-system that is *somehow* linked to the database. The problem with this is that we need to maintain the relation between the files and the metadata, otherwise the system gets into an inconsistent state, which can cause faulty operations.

One solution is that we forbid direct access to files, so *every* change comes from the software, which makes it trivial to keep track of them. Unfortunately it would also mean that our system would be useless until any of the tools of needed in a pipeline is not integrated into it. In fact we want exactly the opposite of this. We want to build a software, that can be useful even if it only handles a small portion of the workflow. This is a strategic decision that lets us develop the software more gradually, and also lets the post-production houses to integrate our software more gracefully. 

The other solution is that we somehow monitor the file-system for changes and update the database accordingly. While this is not unimaginable, with this approach we would lose one of the biggest benefits of a database server: its consistency. It is inevitable that in such a system there are moments, when the database doesn't reflect the state of the file-system exactly. Operations based on those outdated information would yield erroneous results. It's easy to see that these states of inconsistencies would get more frequent and would last longer as the number of files under management and the number of operations on them are growing. It is worth mentioning that Teflon is aimed at feature length films with heavy post-production needs, which in practice translates to millions of big binary files. Unfortunately this path also proved to be unacceptable for us.

Databases also have some other disadvantages for our purposes:

* In order to be usable we need *two* services to run: the database *and* the file-system.
* Both deployment and maintenance is harder since we need to manage two services instead of one.
* We need *two* kind of information transfer between devices, one for each service.
* Archiving would be harder since information would be stored and managed by two different services.

### Our approach

In one sentence the gist of our approach is to **never** store information at multiple places. Since performance constraints force us to store media files in the file-system, in order to keep them at the same place we *must* store metadata there too. So that's what we do, and we are trying to make the best out of it. For example we not only resist to store the same information twice, but we also keep metadata files close to the files themselves, which results in some really nice features.

It is fairly simple how we store metadata about files in Teflon. Metadata for files are stored in hidden directories named `.teflon`. Every file with metadata has a counterpart in the `.teflon` directory, which has the same name as the file, with the `._` extension added to it. Metadata about the directory that contains the `.teflon` directory is stored in the file named `_`.

    files_with_metadata
    ├── .teflon
    │   ├── _                        # metadata about 'files_with_metadata'
    │   ├── video_1.mov._            # metadata about 'video_1.mov'
    │   └── video_2.mov._            # metadata about 'video_1.mov'
    ├── video_1.mov
    └── video_2.mov

### Benefits

With this simple approach we not only solve the original problem, but we also get some really nice side effects for free. For example moving or copying a *directory* with `mv` or `cp -r` moves the metadata about both the directory and the files in it with itself without any extra effort. This also holds for synchronized folders between devices.

The ability to execute automated file transformations is one of the three cornerstone services of Teflon. The fact that we store metadata in files, makes it possible to use the same automation mechanisms to manipulate metadata automatically.

Archiving is also very easy with this organization. Just archive a folder with your favorite tool, and you will be able to restore the files with metadata with the same ease. Again for free.

Of course metadata still can be corrupted, but it is (hopefully) never the software's fault.

### Drawbacks

Like every design decision this one also has some downsides.

In contrast to *folders* basic operations on *files* like moving, copying and linking need special attention. If we want to keep the attached metadata we need to apply the operation on the metadata files as well. While we can achieve this by executing two standard commands, it is much easier and safer to use Teflon to do this, by the `teflon mv`, `teflon cp` and `teflon ln` commands.

We can argue that metadata is more vulnerable to corruption in this setup, since users of the system sooner or later will do some mistakes resulting in corrupted metadata. While this might be true in some theoretical sense, in our viewpoint this is mitigated by the fact that you can use all your existing file-system level tools on your files.

Another drawback is that we need to implement our own search facility instead of using a database's one.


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
