# Teflon
White Paper - v0.0.0

**This document is under heavy development.** If you have any questions feel free to come chat with us on [Gitter](https://gitter.im/teflon-ppp/community). If you have remarks, suggestions or ideas, please create an issue.

## Abstract

Teflon is an open source, file-system based metadata and automation engine designed to enhance digital post-production workflows of large, VFX heavy cinematic productions. Teflon is implemented as an API and a set of application integrations. The reference implementation is written in [Go](https://golang.org), and the reference integrations are written for the [Z Shell](https://zsh.org) and for modern web browses as a GUI. Teflon is an amalgamation of concepts, conventions, techniques and a set of software tools that implement these ideas. Digital post-production of feature length movies and TV series involves the handling of hundreds of terra-bytes of data, spread across hundreds of thousands of files, accessed by thousands of computers and hundreds of users concurrently. Teflon is using some already proven software design principles and techniques to handle this magnitude of loads. Different facilities of the system, like _metadata_, _links_, _contracts_, _users_ and _devices_ are working together to achieve the capabilities Teflon offers. Understanding the basic concepts in details is the key of understanding Teflon's design as a whole.

## 1 - Introduction

In the last decades the film industry went through a dual paradigm shift, both caused by the emergence of new digital techniques. At one hand the acquisition of film footage is departed gradually from film towards digital sensors, and on the other hand the digital manipulation of the film in its _entirety_ and delivery of the final film in digital form became the norm instead of the exception. Digital manipulation of moving pictures involves the editing, the sound design and mixing, grading and visual effects. Among these tasks visual effects are the most demanding, both from the computing and the administrative standpoint. It needs the most time, the most resources, it might involve several VFX houses and several hundreds of artists working on the same film together across the globe.

Teflon tries to ease the pain of the second half of the paradigm shift, by bringing a free and open source post-production management platform to the table, that is capable enough to seamlessly integrate visual effects into the bigger picture of film making and connect different departments . We believe that by changing the dynamics and economy of digital post-production it is possible to create new, more powerful and flexible digital workflows, for the greater benefit of cinematic storytelling.

### 1.1 - Teflon in a Nutshell

![Teflon Schematic Overview](https://github.com/gradient-images/teflon/blob/master/doc/Teflon_Schema.svg)

Teflon works by building a _metadata_ enriched view of file-system directories in RAM and providing a rich and expressive language that can query this data and define pipeline logic. Since the view is in RAM, it can be searched and manipulated very quickly, even if the file-system is very large, possibly having millions of large files. Teflon stores metadata and implement all its management services in a way that keeps the files intact and accessible. This means that _any_ application working with files can benefit from the organizational and automation services of Teflon, even without specific _integrations_. Because all traditional file based tools can stay in use, integration of Teflon into an existing pipelines is pretty easy, and usually it can be implemented gradually. Specially designed and crafted application integrations can further enhance the experience by letting the users access Teflon metadata and the expression language directly from within applications.

Teflon not only stores metadata _about_ files, but it stores metadata _in_ files as well. In other words the implementation is also file based. Files containing the metadata are intentionally kept in close _file-system proximity_ to the files they belong to, in a way that the traditional file-system semantics stay consistent to some extent even _with_ metadata. To be more specific: moving a _directory_ moves all metadata belonging to the directory and all metadata belonging to the objects it contains.

One benefit of this approach is that administrative entities can be _self containing_ and Teflon takes utilize this possibility by introducing the concept of _shows_. In Teflon's parlance a show is a self containing administrative entity that is defined in it entirety by the contents of _one_ file-system directory. Since a show is always self containing, moving and copying a show always results in a fully functional clone. Since everything in a show is defined by files, traditional file based systems can work with it. NFS, Rsync, Git and IPFS all can be used to add additional layers of functionality to Teflon shows. Also since a show can never have external references from itself, a valid show should work independently from where it is _mounted_.

The cost of these benefits is that we need to implement the _Teflon version_ of many basic file-system operations, since traditional file-system semantics are not maintainable beyond directories. Moving, copying and linking file-system objects are prime examples of this retooling. The Teflon version of a tool not only implements the standard functionalities, but also maintains certain relations between the files. One trivial example of this tooling is that the Teflon version of `mv` will move the metadata of _regular files_ too, not just that of directories. Teflon knows where to look for the meta file, and does all the housekeeping. But Teflon's version of `mv` does even more. If Teflon's version of `mv` relocates a file that has links created by Teflon's version of `ln` for example, it can also update the links to point to the new position.

Re-implementing all the basic tools allows us to introduce several new primitives and behaviors. In addition to managed links Teflon defines _contracts_ for defining pipeline logic, _devices_ to manage connected computers participating in the work of file transformations, _users_ to manage human beings participating in the show, and so on.

While most of Teflon's services are accessible without a server, it is the server process that makes Teflon really powerful. A server can _keep_ it's view of the shows under its management in RAM which makes things even faster, can monitor the file-system for changes and run contracts for application without _any_ integration and can serve a powerful graphical user interface for the shows. 

## 2 - File-System Centric Approach

Most of today's post-production management software follows a database centric design. The idea is that they store metadata in a central database, that provides _project state_ and can orchestrate the _pipeline logic_ based on that state. Where different database centric systems differ in design, is that if they store large binary objects in the database or they _maintain_ a consistency between a file-system storing the large binary files. This choice is though because none of the alternatives are without serious consequences. Serving large binary objects from a database management system is _slower_ than a file-system and maintaining consistency between a database and a file-system is _hard_.

Teflon is a _conscious_ and _intentional_ departure from this design pattern, it _does not uses a database management system_, thus it is inherently free from the pressure of the choice explained above. This _core_ design decision has huge implications, in our opinion mostly benefits:

1. Waste amount of software capable of doing _transformations_ on files directly, without moving file in and out from the database.
1. Applicability of modern, content addressed version management software for _managing_ file-systems like git.
1. Best possible performance/reliability ratio.
1. Simplicity and familiarity.
1. One _critical_ service instead of _two_. A Teflon _show_ is accessible when the file-system defining it is accessible and that's it.
1. Administrative entities can be self containing, thus making a copy yields a fully functional replica.
1. Clean, simple and familiar behavioral semantics, that can lead to predictable behavior.

In essence it's a very promising and seemingly elegant design, but all these benefits come for a price: we have to retool all basic file-system operations like _moving_, _copying_ and _linking_ files and provide a programming interface that let the user define pipeline-logic. A database management system _can_ do these things _out of the box_. In addition databases can provide hard _consistency_ guarantees that even the most modern file-systems can not.

Teflon's design is basically all about how we mitigate these problems and hardships to gain a very fast and reliable system, that can manage huge productions.

### 2.1 - Metadata

Teflon stores metadata about file-system objects in files in Teflon directories called `.teflon`. Metadata about the _directory_ `a` is stored in the regular file `a/.teflon/_`. This means that moving the directory to a new location moves the belonging metadata with it. Metadata for the _regular file_ `b` in directory `a` is stored in `a/.teflon/b._`. If `a` is a dir and it has `b` in it, and both has metadata stored by Teflon for them `tree -a a` will yields:

```script
a
├── b
└── .teflon
    ├── _
    └── b._
```

This organization of file-system objects and the belonging metadata files yields the following properties:

1. Moving a directory moves its metadata and _all contained_ objects' metadata with it.
2. Moving a regular file with traditional `mv` _does not_ moves belonging metadata with it.
3. Because of the `._` extension of metadata files, we can use names _without_ this extension in the Teflon directories without the possibility colliding with meta files belonging to files in the object dir.

A metadata file is always a Protocol Buffer message marshaled to a binary file. The messages describe the properties of Teflon objects, which _needs_ persistent _external_ storage. There are two classes of these properties. Properties that can not be produced fast enough for our purposes and therefore need caching, and properties that can not be deduced by analyzing the file-system object itself.

A good example of the first class is a _cryptographic hash value_ of a regular file. The _only_ proper way to obtain it is to calculate it from the file, but it might need seconds to do the calculation. If we are dealing with thousands of files _seconds_ can become prohibitively slow. What we can afford is to calculate the result once, store it, and only update it when the object changes.

In a practical system we will also need to bind metadata to objects that are not deductible from the file itself. These properties can be _system managed_ metadata that are declared and used by Teflon itself and _user metadata_ that is defined by the user and possibly used by the pipeline logic.

For the sake of safety Teflon attaches the cryptographic hash of the metadata file to be able to detect data corruption.

#### 2.1.1 - Embedded Metadata

Some file types supports the storage of arbitrary metadata. For example a JPEG file can store EXIF metadata like _location_, _author_, _exposure date_, etc. Teflon is designed to extract this embedded _arbitrary_ metadata from files, and cache it in its fast and efficient format. In addition to this, Teflon enables the user to _override_ certain values without destroying the original embedded source.


### 2.2 - Consistency and Reliability

Database management systems are chosen by system architects primarily because of the _consistency guarantees_ they provide. _Atomicity_, _transactions_, _rollback_ are just some of the useful behavioral primitives databases provide. Giving up on databases of course also means giving up on these features. While this might seem _dangerous_ at first, in practice we can substitute these behavioral primitives by other means. To further differentiate our new design we say that Teflon prioritize _reliability_ over _consistency_.

First of all it is much easier to grasp the concept of reliability, since it is a practical phenomenon while consistency is a theoretical term. In fact it is very hard and sometimes impossible to tell exactly if a system is in a consistent state or not, since it can be a matter of interpretation. On the other hand it is always pretty easy to decide if a system is reliable or not.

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

Teflon provides an API for manipulating files, and it provide _integrations_ that are _tools_ that uses the API to fulfill their functionality. This architecture leads to the fact that until one uses the tools Teflon provides, the API can maintain the consistency between the objects.

In practice there is a command defined in the API for moving around Teflon objects and the `Zsh integration` provides a _tool_, namely `teflon move` that uses the API function to do the actual work. Until one uses a `teflon move` instead of Unix's `mv`, she can be sure about that for example metadata is moved with the object. When someone decides to make an integration, she only needs to use the Teflon API to provide the benefits Teflon objects provide.

The rule of thumb here is: _use the Teflon provided tools and be safe, or use the standard tools when you know what you are doing_.


#### 2.2.4 - Server

Teflon is implemented in a way that a single executable called `teflon` is can be used as a stand alone tool and as a server process running continuously. If a Teflon server is running it writes itself into the *show root*'s metadata, that prevents other `teflon server` commands to start managing the show. It also provides a way of other `teflon` processes to connect to the server process and let it process the request.

This architecture allows us to introduce even more features which would be not possible by simple _tooling_. For example the server can _watch_ show directories for changes, that makes busy-evaluation possible, can analize tasks given by the users to find possible conflicts, load ballance between shows and devices, and serve and manage browser based graphical interface clients.

When the a Teflon process can not connect to a server it builds it's own tree of Teflon objects in RAM, enough to do the task it's instructed to do and then exits destroying this view. By using this server architecture we can keep large parts of the shows' views in RAM, making complex operations as fast as possible.


### 2.3 - Special Objects

Teflon defines a finite number of so called _special objects_. These are normal file-system objects with metadata attached to them the same way as to any other Teflon object. They are special because the API defines some sepcial functionality and behavior for them.


#### 2.3.1 - Shows

*Show* objects are special objects that represent a *show root*. They represent _administrative_ enitites in contrast of normal Teflon objects that usually represent assets or cinematic structures. A Teflon object is a show if it has it's `Show` metadata field defined. As we stated earlier one important property of a show object that its children objects can never reference non-children objects from it.


#### 2.3.2 - Links

Teflon _links_ are special objects created by the `Link()` API call. In Teflon we distinguish two kinds of links, _inner links_ and _outer links_. An inner links two objects that belong to the _same_ show. They are implemented as relative symbolic links, but they are _managed_ so if the target is moved by the `Move()` API call Teflon will update the symbolic link to maintain the relation. It is always the _link_ that _defines_ the link relationship, but the _target_ maintains a cache of the links it knows about to make it easy and fast to update those when moved.

_Outer_ links are trickier since they are the _only_ objects that are allowed to point otside of a show. Hard links are implemented as managed _hard links_ in contrast to inner links which use symbolic links. One consequence of this is that outer links can only refer to regular files and _not to directories_.


#### 2.3.3 - Contracts

Contracts are objects that can bind different actions for different system changes, called _events_. A contract consists of a _target_ definition that selects the files _subject_ to the contract, and a set of _event handlers_ describing the actions that need to take place if a certain event ocures.

There is a strickt rule of how contracts work: they can only affect objects _under_ the object hierarchy they are _defined on_. Contracts are _defined on_ an object if they are in the `.teflon/contract` directory of that object. Contract objects living outside of a `.teflon/contract` dir are ignored by the system.

Contracts are hierarchical, so a contract object can have other contract objects in it. Subcontracts got only evaluated if the parent contract matches the object being processed.  

See the chapter about [Programming Teflon]() for further details about contracts.


#### 2.3.4 - Sequences

Sequences are _special objects_ holding together numbered files, as if they would be one object. Teflon provides a rich and powerful interface to manage and manipulate such objects. Sequences store metadata about the individual frames slightly differently compared to regular Teflon objects. A sequence's metadata is assembled from the metadata of the individual frames in the sequence. Teflon takes care of this assembly process by merging all shared metadata entries into an entry defined on the sequence object and it collects the remaining changing values into _one_ possibly large meta file.


#### 2.3.5 - Users

Users are special objects representing a person be it natural or legal. They are implemented as a _user card file_ describing the person and some specific Teflon metadata describing the person's relations in regard of the show where the card object is present.


#### 2.3.6 - Devices

Devices are special objects somewhat similar to users but they describe computers in relation with the show where the device object is present. As with users they are implemented as a _device card file_ that describes the device and some attached Teflon metadata that describes the device's role in regard of the show the card file is in.


#### 2.3.7 - Transformations

Transformations are special objects that store _all_ the dependencies of the object they are defined on. Transformation metadata is attached to the resulting objects by the system during a system managed _transformation_ process. Dependencies include the text of the script that makes the transformation and the files referenced by the processes running by the script, including the executables themself.


## 3 - Teflon Expressions

In addition to retooling the basic file-system operations we needed to design and develop a new expression language that can leverage all the special properties of Teflon and allows the users to define their own pipeline logic.

Teflon expressions always return _one_ JSON compatible value. A values can be of type _string_, _number_, _array_, _object_, _true_, _false_ and _nil_. 

Teflon expressions has two optional parts, one for selecting metadata called _meta selector_ and one for selecting objects called _object selector_. The two part is separated by the `@` sign and they follow a completely different syntax with overlapping parts.


### 3.2 - Object Selectors

Object selectors are the Teflon's means of matching file-system objects. They are similar to Unix paths in concept, but they natively support features traditionally implemented in a _shell_. Teflon's target notation heavily influenced by Zsh's globbing and it tries to stay as close to it as possible.


#### 3.1.1 - Show-absolute notation

If an _object selector_ starts begins with `//` it will refer to the show current _file-system context_ belongs to. On the command line the file-system context is the current working directory. 

```
//                    # The show the working directory belongs to.
//assets/dailies      # The dailies of the current show in a TRC Default show.
```

#### 3.1.1 - Zsh compatible globbing

Globbing operators `*`, `?`, `[]`, `**`, `{}`, `()` are working the same way as they do in Zsh. Note that we did not reimplemented Zsh's `<>` globbing for numbered sequences because we designed our own version of sequence matching.

```
//vfx/Sc_*            # All objects immediately under //vfx with their name starting with "Sc_"
//vfx/**/*.exr        # All exr files under //vfx recursively
```

#### 3.1.2 - Sequence Notation

Teflon uses the `#` sign to match numbers in object names. One `#` will match _all_ numbers. Note that if you have to match _more than one number_ on a given level, you need to use two `#`s. When matching sequence selectors are frame padding agnostic. A `#` will match both `1` and `0001`, but please note that when the sequence notation is used for _generating_ sequences, it will _never_ use frame padding.

To select certain parts of a numbered sequence one can put a _sequence selector_ between two `#`s. A sequence selector is a list of _range selectors_. Range selectors can address evenly distributed parts of the sequence between two values. The _range operator_ is `..`. Range selectors can have an optional _step_ defined with an `x` and a step value appended to the end of a range selector. For example `1..100x.25` will match all files between 1-100 with the fractions .25, .5, .75. 

Teflon's sequence notation supports negative numbers and fractional numbers correctly.

MISSING DETAILS: relative addressing, open ranges, generators.

```
//assets/dailies/**/exr/*.#1..100#.exr
``` 


#### 3.1.3 - Special Object Notation

_Special objects_ are system defined object types like _users_, _contracts_, _devices_, etc. They usually (but not always) live in the Teflon directory of the object they are associated with in a directory with the corresponding name. For example contracts live in the `.teflon/contract` directory, user definitions live in the `.teflon/user` directory. Since these objects are just files with Teflon metadata attached to them, it is perfectly viable and valid to access them as any other file under the show. For example a user named "Mate" defined on the show object can be accessed by //.teflon/user/Mate.

While that works it makes reading and writing such addresses harder than necessary. You can make this a little shorter and arguably readable by _casting_ the target with the _special object notation_. A capital letter followed by round brackets cast the target enclosed into a special object.

```
//U(Mate)                          # Addresses //.teflon/user/mate
//assets/dailies/C(mov)/alexa      # Addresses //assets/dailies/.teflon/contract/mov/alexa
//assets/dailies/C(mov/alexa)      # Same as above
//assets/dailies/C(mov)/C(alexa)   # Addresses //assets/dailies/.teflon/contract/mov/.teflon/contract/alexa
```

Note that the system will print special object paths in this notation whenever it can.


#### 3.1.4 - Conditions

We can add filtering conditions to targets with the `@(<expression>)` notation at _each matched level_. The _expression_ evaluates for _bool_ in the context of every match the pattern returns and the match gets deleted if the result is _false_. The condition must be the last part of the match at a given level.

```
# All exr files in the current project that's xres is greater than 2048 pixels
//**/*.exr@(image.xres>2048)

//vfx/Sc_*@(assignee="Mate")/**/out/*@(file.isdir&&!accepted)
```


### 3.2 - Addressing Metadata

From the user's perspective metadata identifiers are _case insensitive_. `File`, `file` and `FILE` will address the same metadata field independently from the exact spelling of stored name. While accessing is case insensitive, the system stores the identifier as the user sets it. This is important because metadata fields with all capital letters can be exported by Teflon's _environment facility_.

Metadata is hierarchical and we can use the `.` operator to select member entries of a metadata entry.

```
file          # Addresses the File field.
file.name     # Addresses the Name field of the File field.
```

List members are accessed by the `[]` operator.

```
contract.subjects         # A list of all subjects of a contract object.
contract.subjects[0]      # First subject in the list.
```


### 3.3 - Expressions

Expressions follow a C-like syntax. The basic expression operators like `+`, `-`, `*`, `/`, `%`, `()` and function calls of the form `f()` works as expected.

What is _special_ about Teflon expressions is that they _must_ be _paired_ with a _target_ to provide a _context_ to the expression. If the target returns more than one match the expression gets evaluated for every one of them with the match as the context. 

```
file.name@.                                       # File name of working directory.
image.xres*image.yres@panda.exr                   # Number of pixels in 'panda.exr'.
[file.name,file.size]@//vfx/Sc_*                  # File name and size of all objects with names starting with 'Sc_'.
{Name:file.name,Size:file.size}@//vfx/Sc_*        # Same but the result is an object with two fields.
```


### 3.4 - Commands and Scripts

Targets and expressions are a concise way of querying a Teflon show, but they do not change the _state_ of the system. To change the system state one should issue a _command_. Commands can be issued by calling the `teflon` executable from the command line or from a _shell script_. Introducing our own interpreter and scripting syntax would open up interesting and promising possibilities, but for the moment we decided to rely on Zsh's facilities for scripting.

This is the reason commands follows common Unix idioms. To run a command you should supply exactly one sub-command to the `teflon` executable. `teflon` accepts flags in the standard Posix long and short formats. The main difference between the `teflon` command is that the it expect _targets_ and _expressions_ as arguments instead of simple file paths. Note that simple file paths are valid Teflon targets, so you can use them at will, but you can use Teflon's advanced capabilities as well.

Since most Teflon commands accepts multiple targets and traditional relative and absolute paths are valid targets, you can use your shells globbing for some extents, but for advanced usage it is better to rely on Teflon's native features. Use double quotes around your targets and expressions to protect them from your shell's globbing.

The `teflon` command has some common patterns that is good to know about. For example if there is no target specified the default target is the current working directory.

```
% teflon get          # Gets all metadata of the current working directory.
% teflon get show@    # Gets 'Show' metadata field of the working directory.
% teflon get show     # Without the '@' it is a target, so it will get all metadata from the object named 'show'. 
```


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

### 5.1 - Target Conditions

### 5.2 - Event Handlers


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
