# Teflon
White Paper - v0.0.0

**This document is under heavy development.** If you have any questions feel free to come chat with us on [Gitter](https://gitter.im/teflon-ppp/community). If you have remarks, suggestions or ideas, please create an issue.

## Abstract

Teflon is an open source, file-system based digital post-production framework for large, VFX heavy cinematic productions. The _system_ is an amalgamation of concepts, conventions, techniques and a set of software tools that implement the ideas and possible workflows of Teflon. Digital post-production of feature length movies involves the handling of hundreds of terra-bytes of data, spread across hundreds of thousands of files and hundreds of users and processes accessing these files concurrently. Teflon is using some already proven software design principles and techniques to handle this magnitude of loads. Different facilities of the system, like metadata, links, contracts, users and devices are working _together_ to achieve the capabilities Teflon offers. Understanding these concepts in details is the key of understanding the system's design as a whole.

## 1 - Introduction

In the last decades the film industry went through a dual paradigm shift, both caused by the emergence of new digital techniques. Both the acquisition of film footage is departed gradually from film towards digital sensors, and the digital manipulation of the film in it entirety and digital delivery became the norm. Digital manipulation of moving pictures involves the editing, the sound design and mixing, grading and visual effects. Among these tasks visual effects are the most demanding, both from the computing and the administrative standpoint. It needs the most time, the most resources, it might involve several VFX houses working on the same film, with hundreds of artists involved across the globe.

Teflon tries to ease the pain of the second half of the paradigm shift, by bringing a free and open post-production management platform to the table, that is capable enough to seamlessly integrate visual effects into the bigger picture of film making. We believe that by changing the dinamics and ergonomy of digital post-production it is possibble to create new, more powerful and flexible digital workflows, for the geater benefit of cinematic storytelling.

### 1.1 - Teflon in a Nutshell

Teflon works by building a view of a file-system under its management in memory. This view is enriched with metadata and can be searched and manipulated very quickly, even if the file-system is very large and has millions of files. Teflon does this in a way that keeps the files intact and accessible, so any application that works with files can use them as usual. This makes integration of Teflon into existing pipelines pretty easy and straightforward, with the possibility of gradual integration.

Teflon not only stores metadata _about_ files in a file-system, but it stores metadata _in_ files as well in the _same_ file-system. In other words the implementation is also file based. Files containing the metadata are in close _file-system proximity_ to the files they belong to, in a way that moving a _directory_ moves all metadata belonging to the directory and all metadata belonging to the objects it contains. One huge benefit of this approach is that administrative entities can be self containing.

In Teflon's parlance a *show* is a self containing administrative entity that is defined in it entirety by the contents of *one* traditional file-system directory. Since a show is always self containing, moving and copying a show always results in a fully functional clone. Since everything in a show is defined by files, traditional file based systems can work with it. NFS, Rsync, Git and IPFS all can be used to add layers of functionality to Teflon shows. Also since a show can never have external references from itself, a valid show should work independently from where it is _mounted_.

The cost of these benefits is that we need extensive tooling, and implement the Teflon _version_ of many basic file-system operations, like moving, copying and linking file-system objects among others. The Teflon version of a tool not only implements the standard functionalities, but also maintains certain relations between the files. One trivial example of this tooling is that the Teflon version of `mv` will move the metadata _with_ the regular files too, not just with directories. Teflon knows where to look for the meta file, and does all the housekeeping. But Teflon's version of `mv` does even more. If Teflon's version of `mv` relocates a file that has links created by Teflon's version of `ln`, it will also update the links to point to the new position.

Re-implementing all the basic tools necessary for our goals allows us to introduce several new primitives and behaviors. In addition to managed links Teflon defines _contracts_ for defining pipeline logic, _devices_ to manage connected computers participating in the work, _users_ to manage human beings participating in the show, and so on.

While most of Teflon's services are accessible without a server, it is the server that makes Teflon real powerful. A server can keep it's view of the shows linked to it in memory which makes things much faster, can monitor the file-system for changes and run contracts for application without _any_ integration and can serve a powerful graphical user interface for the shows. 

## 2 - File-System Centric Approach

Most of today's post-production management software follows a database centric approach. The pattern is that they store metadata in a central database, that can orchestrate the _pipeline logic_ based on it. Where these database centric systems differ, is that if they store large binary objects in the database or they maintain a consistency between a file-system. The reason behind sticking to the file-system is performance rooted. Serving large binary objects from a database is inherently slower than serving it from the file-system, since the database itself is file-system based.

Teflon is a _conscious_ departure from this common database centric design. Since one of Teflon's main ambition is to become the _fastest_ post-production management system available, we decided to try to build a system which doing it the other way around: we store _metadata_ on the file-system, where the objects _are_. This has some obvious benefits like performance, simplicity, familiarity, but of course it has it's downsides as well.

The _one_ most important property that we lose by departing from the database centric design is the _consistency_ databases provide for a system. The real challenge of designing a practical file-system based pipeline engine is to address this problem. Teflon addresses the problem of consistency by a careful design of _protocols_ and _tools_ that are implementing those protocols.

### 2.1 - Consistency

Teflon approaches consistency just as _differently_ as it approaches the problem of metadata. While in a database centric design the consistent state is the _norm_ and the inconsistent state is the _exception_ in Teflon it's _almost_ the opposite. Teflon's approach is based on the idea that we accepts the fact that the underlying file-system is in constant change.

What Teflon does is that it _knows_ about these changes, so it can magage them effectively. Teflon knows about the changes because most of the time it is itself who runs the tasks causing those changes. Because of this the rule of thumb with Teflon is that _you're quiet safe until you use Teflon's own tools_. In other words only use traditional Unix tools for the tasks that Teflon also has tool for, _when you know what you are doing_.

Teflon's approach of consistency is more intricate than that. There are certain _strategies_ that Teflon follows to prevent inconsistent state. One strategy of this kind is that we _define_ the possibble states that the system might be in and might know about. Another is that is that we always _store_ information in only _one place_ and if we need _double linking_ for better performance, we always clearly declare which side of the double link is a _cache_ and what are the _cache semantics_. Yet another strategy is to atomize and serialize operations through careful tooling and the server process.

### 2.2 - Tooling

Maintaining the consistency of a workflow management software is absolutely key for the system to succeed in practice. Teflon's approach is to provide tools that are designed to maintain the system's consistent state. For example moving a directory moves the associated metadata with the directory, but if you move a regular file with the standard `mv` command, you will leave the belonging metadata file behind.

Teflon solves this problem by providing its own _move_ command through the API. Different application integrations can use this API to implement tools that move Teflon objects around. For example the Zsh integration provides the `teflon move` command, which does this in a quintessential form. `teflon move` not only maintains relations across file-system objects, like metadata files, but can also trigger events based on the actions it executes.


### 2.3 - Shows

### 2.2 - Addressing File-System Objects

Teflon has it's own notation to address files in the file-system. It is very similar but not the same as Unix paths. In fact traditional _absolute_ and _relative_ Unix paths are valid Teflon paths as well and will work the same in the sense that they will point at the same file-system object.

Teflon paths has three main differences compared to Unix paths. They support the _show absolute notation_, the _special object_ notation and they support _globbing_.

2.2.1 - Show Absolute Notation

 Show-absolute paths start with more than one `/` character. `//` addresses the _show_ the _working directory_ is in, and `///` points at the show containing the show we are _in_. 

2.2.1 - Native Globbing

In addition to show absolute notation, standard Unix globbing, Zsh's `**` and `{}` semantics and Teflon's sequence notation are all supported natively. Hidden files are _not_ matched by default. Note that native support of globbing on the path level means that a _one_ path not necessarily addresses only _one_ file-system object.

Here are some valid Teflon paths:

```
//                                 # The show we are in.
//vfx/Sc_*                         # All objects that name start with `Sc_` in the show's `vfx` dir.
//{vfx,sound}/out                  # The `out` dirs in the show's `vfx` and `sound` dirs.
//vfx/**/Sh_*                      # All objects that start with `Sh_` _anywhere_ under vfx.
//vfx/**/out/Clip*/*.#1-15#.exr    # The first 15 exr frame of Clip dirs in `out` dirs anywhere under vfx.
```

2.2.2 - Special Object Notation

_Special objects_ are system defined object types like _users_, _contracts_, _devices_, etc. They usually (but not always) live in the Teflon directory of the object they are associated with in a directory with the corresponding name. For example contracts live in the `.teflon/contract` directory, files describing users live in the `.teflon/user` directory and so on. Since these objects are just files with Teflon metadata attached to them, it is perfectly viable and valid to access them as any other file under the show. For example the file defining a user named "Mate" on the top level of the show object can be accessed by //.teflon/user/Mate.

While that works it makes reading and writing such addresses harder than necessary. If we have another way to tell the system that we are trying to address a user object then we can get rid of the boilerplate `.template/user` part of the path. For example in the Zsh integration most of the commands accepts the _type selector flags_ like `-U` for users, `-C` for contracts and so on. If such a flag is set we can substitute the `.template/user` part with a simple `@` character. If the `-U` flag is set, all `@` will be substituted with `.template/user`. We can force this behvior in the target string itself with the _casting_ notation. If you put a _name selector_ with `U()` it will resolve as a _user selector_, so `U(//@/*)` will select all the users in the show root.

Printing of special objects also happens in this special object notation.

2.2.3 - Advanced Features

Note that a Teflon paths can have a _condition_ attached to them with the `@()` operator. We discuss conditions in more detail in [Contracts](#5---contracts), while we discuss the _sequence notation_ in [Sequences](#7---sequences).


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

Metadata addressing from the user's point of view is _case insensitive_. The Go implementation _is_ case sensitive, but on the command line one can access the underlying `File` struct of an object either by `File` or `file` or even `fIlE`. This is the development community's responsibility to avoid naming collisions inside the system defined metadata struct. On the top level there are reserved names for the system. Teflon will refuse to write to these directly and will throw an error. Reserved top level metadata names are:

* `file`
* `path`
* `show`
* `contract`
* `user`
* `device`
* `image`
* `seq`

Metadata is hierarchical. You access members of a metadata entry by the `.` operator. For example `file.name` accesses the `File` struct's `name` field. The system manages this hierarchy for the user, so `mm.a` and `mm.b` is set to some value and then `mm` gets renamed to `MyMeta`, it changes both entries addresses to `MyMeta.a` and `MyMeta.b`. Even if addressing is case insensitive, the system remembers the way you named your entries, and you can use this for nicer display of your names.

Grouping your metadata is considered _good practice_. How you group it is up to you. For example you can collect your site specific metadata under your site's name. This has several advantages. For example under your group name you don't have to avoid reserved words. Even greater advantage is that you can avoid collision with other studios' configs.

Metadata and Teflon paths can be combined with the `@` operator. For example file.name@// will access the show's file name and `melonfx.deadline@//vfx/**/*Sh_*` will address the `melonfx.deadline` entry of all files under `vfx` with the string `Sh_` in their name.

If you need to access more then one metadata entry you can define a list of entries with the `,` operator. For example `file.name,melonfx.deadline@//vfx/**/*Sh_*` will address the `file.name` attribute too.


## 4 - Consistency and Tooling



## 5 - Contracts

Contracts are _special objects_ that are capable of describing _pipeline logic_. A contract consists of a _target_ and _enent handlers_. If an object matches an event's target we say the object is _under_ that contract. A contract's target _must_ be _ralative_ and can not use the `..` operator. This rule is in force to limit every contract's reach into the directories underneath the object where they are defined. This makes contract discovery very fast and clean, and makes sure that moving an object with contracts defined on it does not influence the world by shady side effects.

## 5.1 - Target Conditions



When an event  a given file matches the contract's target and an event ocures that has a envent handler defined to the given event, 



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
