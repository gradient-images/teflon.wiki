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

Most of today's post-production management software follows a database centric design. The idea is that they store metadata in a central database, that provides _project state_ and can orchestrate the _pipeline logic_ based on that state. Where database centric systems differ in design, is that if they store large binary objects in the database or they _maintain_ a consistency between a file-system storing the large binary files. This choice is though because none of the alternatives are without serious consequences. Serving large binary objects in a database management system is _slow_ and maintaining consistency between a database and a file-system is _hard_.

Teflon is a _conscious_ departure from this design pattern, it _does not uses a database management system_, thus it is inherently free from the pressure of the choice explained above. This _core_ design decision has huge implications, mostly benefits:

1. Waste amount of software capable of doing _transformations_ on files.
1. Modern, content addressed file management software and techniques for _managing_ file-systems.
1. Best possible I/O performance and reliability.
1. Simplicity and familiarity.
1. One _critical_ service instead of _two_. A _show_ is accessible _when_ the file-system defining it is accessible.
1. Administrative entities can be self containing, thus making a copy yield a fully functional replica.
1. Clean and simple behavioral semantics, that can lead to predictable behavior of the system.

In essence it's a very promising and seemingly elegant design, but all these benefits come for a price: we have to retool all basic file-system operations like _moving_, _copying_ and _linking_ files. We also have to provide a metadata facility and we have to make the whole system programmable. A database management system _can_ do these things _out of the box_. In addition databases can provide _consistency_ guarantees even most modern file-systems can not.

Teflon's file-system centric design approach is about how we mitigate these problems and hardships to gain a very fast and reliable system, that can manage huge productions.

### 2.1 - Metadata

Teflon stores metadata about file-system objects in files in Teflon directories called `.teflon`. Metadata about the _directory_ `a` is stored in the regular file `a/.teflon/_`. This means that moving the directory to a new location moves the regarding metadata with it. Metadata for the _regular file_ `b` in directory `a` is stored in `a/.teflon/b._`. If `a` is a dir and it has `b` in it, and both has metadata stored by Teflon for them `tree -a a` will yields:

```script
a
├── b
└── .teflon
    ├── _
    └── b._
```

This organization of file-system objects and the belonging metadata files yields the following properties:

1. Moving a directory moves its metadata and _all contained_ objects' metadata with it.
2. Moving a regular file with traditional `mv` _doesn not_ moves its metadata with it.
3. Because of the `._` extension of metadata files, we can use names _without_ this extension in the Teflon directories without the possibility colliding with meta files belonging to files in the object dir.

A metadata file is always a Protocol Buffer message marshaled to a binary file. The messages describe the properties of Teflon objects, which _needs_ persistent _external_ storage. There are two classes of these properties. Properties that can not be produced fast enough for our purposes and therefore need caching, and properties that can not be deduced by analyzing the file-system object itself.

A good example of the first class is a _cryptographic hash value_ of a regular file. The _only_ proper way to obtain it is to calculate it from the file, but it might need seconds to do the calculation. If we are dealing with thousands of files _seconds_ can bacome prohibitively slow. What we can afford is to calculate the result once, store it, and only update it when the file-system object has changed.

In a practical system we will also need to bind metadata to objects that are not deductible from the file itself. These properties can _system managed_ metadata that are defined in Teflon itself and _user metadata_ that are defined by the user and possibly used by the pipeline logic the user provides through configuration.


### 2.2 - Consistency and Reliability

Database management systems are chosen by system architects primarily because of the _consistency guarantees_ they provide. _Atomicity_, _transactions_, _rollback_ are just some of the useful behavioral primitives databases provide. Giving up on databases of course also means giving up on these features. While this might seem _dangerous_ at first, in practice we can substitute these behavioral primitives by other means. To further differentiate our new design we say that Teflon prioritize _reliability_ over _consistency_.

First of all it is much easier to grasp the concept of reliability, since it is a practical phenomenon while consistency is a theoretical term. In fact it is very hard and sometimes impossible to tell if a system is in a consistent state or not, since it can be a matter of interpretation and outer circumstances. On the other hand it is always pretty clear that if a system is reliable or not.

Because of this we focus on reliability, and carefully design and implement our architecture and tools in a way that provides _enough consistency_ to match our reliability and performance goals. We are doing this by following certain design strategies.


#### 2.2.1 - Store Once, Cache When Needed

Teflon is architected in a way that the _definitive source_ of the information is always declared precisely, and if a piece of information needs storage the resulting _copy_ is always in a _cache_ relationship with the original source, with well defined semantics. We can define these semantics in the implementation of the API. For example hash values are calculated by the API so we can clearly define that the source of the information is the hash function over the file, and what we save to the metadata file is the cached version of the result.

In fact the core design decision of Teflon, that we only rely on the file-system, is a manifestation of this strategy. By storing _every_ object that describes a _show_ in _one_ ordinary file-system directory, we made archiving, replication and sharing much easier and much less error prone.


#### 2.2.2 - Simplicity

While Teflon is a rather complex system it is carefully crafted from _simple_, easily approachable parts. We find it very important to make it easy for our users to understand these building blocks fully, which leads a very good understanding of the system as a whole. Wherever it is possible we are simplifying system logic to the _minimum_ that is practically feasible. The prime example of this strategy that we _force_ shows to be self containing.

Making this one single rule brings a multitude of benefits to the table:

* Structural consistency. A state is defined by one single directory.
* Mount point independence.
* Nicer cleaner language syntax.
* Clearly defined _finite_ set of objects.

One can argue that it can be useful to reference objects from the outside world. For example when a site maintains a _library_ of assets, it would be nice to reference them instead of copying them into the show. It would _save space_ and it would _receive updates_ when the asset maintainer applies changes. We decided to forbid outside references because there are other and better means of maintaining those kind of relations. When the need arises for an outside reference we can create a _hard link_ to the referenced _file_. This solution has the property of space savings and even updating to some extent, without breaking the prohibition of outside references. Hard links even have some properties that direct outside references lack. The referenced file can be moved or removed from the source, and the file stays accessible. See the [Links] chapter for further detail, about how Teflon manages inner and outer links and adds even more useful behavioral semantics.


#### 2.2.3 - Tooling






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
