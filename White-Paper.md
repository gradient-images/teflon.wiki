# Teflon
White Paper - v0.0.0

**This document is under heavy development.** If you have any questions feel free to come chat with us on [Gitter](https://gitter.im/teflon-ppp/community). If you have remarks, suggestions or ideas, please create an issue.

## Abstract

Teflon is an open-source, file based digital post-production engine and framework for large, VFX heavy cinematic productions. The _system_ is an amalgamation of concepts, conventions, techniques and software tools that implement the ideas and possible workflows of Teflon. Digital post-production of feature length movies involves the handling of hundreds of terra-bytes of data, spread across hundreds of thousands of files and hundreds of users and processes accessing these files concurrently. Teflon is using some already proven software design principles and techniques to handle this magnitude of loads. Different facilities of the system, like metadata, links, contracts, users and devices are working _together_ to achieve the capabilities Teflon offers. Understanding these concepts in details is the key of understanding the system's design as a whole.

## 1 - Introduction

In the last decades the film industry went through a dual paradigm shift, both caused by the emergence of new digital techniques. Both the acquisition of film footage is departed gradually from film towards digital sensors, and the digital manipulation of the film in it entirety and digital delivery became the norm. Digital manipulation of moving pictures involves the editing, the sound design and mixing, grading and visual effects. Among these tasks visual effects are the most demanding, both from the computing and the administrative standpoint. It needs the most time, the most resources, it might involve several VFX houses working on the same film, with hundreds of artists involved across the globe.

Teflon tries to ease the pain of the second half of the paradigm shift, by bringing a free and open post-production management platform to the table, that is capable enough to seamlessly integrate visual effects into the bigger picture of film making. We believe that by changing the dinamics and ergonomy of digital post-production it is possibble to create new, more powerful and flexible digital workflows, for the geater benefit of cinematic storytelling.

### 1.1 - Teflon in a Nutshell

Teflon is a software that can build up a view of a file-system in memory. This view is enriched with metadata and can be searched and manipulated very quickly, even if the file-system is very large and has millions of files in it. Teflon does this in a way that keeps the files intact and accessible, so any application that works with files can use them as usual. This makes integration of Teflon into existing pipelines pretty easy and straightforward, with the possibility of gradual integration.

Teflon not only store metadata *about* files, but it stores metadata *in* files as well. Files containing the metadata are in close *file-system proximity* to the files they belong to, in a way that moving a *directory* moves all metadata belonging to the directory and all metadata belonging to the objects it contains. One upside of this approach is that administrative entities can be self containing.  

In Teflon's parlance a *show* is a self containing administrative entity that is defined in it entirety by the contents of *one* traditional file-system directory. Since a show is always self containing, moving and copying a show always results in a fully functional clone. It can be even be put under revision control by Git or some other similar tool. Also since a show can never have external references from itself, it can work independently from where it is mounted.

The cost of these benefits is that we need to retool all the basic file-system operations, like moving, copying and linking, etc. Teflon implements standard functionalities while maintaining certain relations between the files. One trivial example of this behavior is that while the standard `mv` command does will not move Teflon metadata with regular files, the `teflon move` command will. Teflon knows where to look for the meta file, and does all the housekeeping necessary for the operation.

Re-implementing these tools allows us to introduce several new primitives and behaviors. For example *Teflon links* are managed symbolic links, that can maintain their relation not only when the link is moved but also when the target is. Teflon manages these relations by the extensive use of bidirectional references between objects, which makes these operations as fast as possible.

Teflon can automate administrative actions and digital transformations by *contracts*. Contracts are *special objects* defined by a condition and a set of scripts. If an object matches a contract's condition and an *event* occurs that has a corresponding script in the contract, the system executes the script to *fulfill* the contract. Events are triggered by the tools or a running *Teflon server* that is watching the file-system for changes.

Next to file-system monitoring the Teflon server also manages the networking aspects of Teflon. This involves maintaining relations with other devices running Teflon and serving the web based *GUI* for the users.

## 2 - File Based Approach

### 2.1 - Shows

### 2.2 - Addressing File-System Objects

Teflon has it's own notation to address files in the file-system. It is very similar but not the same as Unix paths. In fact traditional _absolute_ and _relative_ Unix paths are valid Teflon paths as well and will work the same in the sense that they will point at the same file-system object.

Teflon paths has two main differences compared to Unix paths. They can be _show absolute_ and they support globbing. Native support of globbing on the path level means that a _one_ path not necessarily addresses only _one_ file-system object. Show-absolute paths start with more than one `/` character. `//` addresses the _show_ the _working directory_ is in, and `///` points at the show containing the show we are _in_.

In addition to show absolute notation, standard Unix globbing, Zsh's `**` and `{}` semantics and Teflon's sequence notation are all supported natively. Hidden files are _not_ matched by default. Here are some valid Teflon paths:

```
//                   # The show we are in
//vfx/Sc_*           # All objects that name start with `Sc_` in the show's `vfx` dir
//{vfx,sound}/out    # The `out` dirs in the show's `vfx` and `sound` dirs
//**/Sc_*            # All th starting
```

## 3 - Metadata

Teflon stores metadata about file-system objects in files in Teflon directories called `.teflon`. Metadata about the _directory_ `a` is stored in the regular file `a/.teflon/_`. This means that moving the directory to a new location moves the belonging metadata with it. Metadata for the _regular file_ `b` in directory `a` is stored in `a/.teflon/b._`. If `a` is a dir and it has `b` in it, and both has metadata stored by Teflon for them `tree -a a` will yields:

```script
a
├── b
└── .teflon
    ├── _
    └── b._
```

This organization of file-system objects and the belonging metadata files yields the following properties:

1. Moving a directory moves its metadata and _all contained_ objects' metadata with them.
2. Moving a regular file with traditional `mv` _doesn not_ moves its metadata with it.
3. Because of the `._` extension of meta files, we can use _normal_ names in the Teflon directories without the possibility colliding with meta files belonging to files in the object dir.

A metadata file is always a Protocol Buffer message marshaled to a regular file in binary form. The message describes the properties of a Teflon object, which needs persistent storage. There are two classes of these properties. Properties that can not be produced fast enough for our purposes and therefore need caching, and properties that can not be calculated by analyzing the file-system object itself.

A good example of the first class is a _cryptographic hash value_ of a regular file. The only way to obtain it is to calculate it from the file, but it might needs seconds to do the calculation. If we are dealing with thousands of files _seconds_ is not acceptable, since the system would be prohibitively slow. What we can afford is to calculate the result once, store it, and only update it when the file-system object has changed.

In a practical system we will also need to bind metadata to objects that are not deductible from the file itself. These properties can _system managed_ metadata that are defined in Teflon itself to aid system functionality and _user managed_ metadata that are defined by the user and used by the configuration the user defines.  

### 3.1 - Addressing Metadata

## 4 - Tooling

## 5 - Contracts

## 6 - Links

## 7 - Sequences

## 8 - Media

## 9 - Administration

### 9.1 - Users

### 9.2 - Devices

### 9.3 - Command Line Interface

### 9.4 - Web Interface

## 10 - Application Integrations

## 11 - Server

### 11.1 - File-system watching

## 12 - Development model

### 12.1 - Documentation

### 12.2 - The Reference Configuration
