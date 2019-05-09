Welcome to the Teflon Glossary! Film post-production has its own lingo which is not always without ambiguities. This document tries to define the terms used in the [Design Proposal](Design-Proposal), the [Reference Configuration](Reference-Configuration) and the [code](https://godoc.org/github.com/gradient-images/teflon). Terms written in *italics* in these documents are good candidates of being defined here.

## General Terms

* **directory**: The terms *directory*, *dir* and *folder* are interchangeable, they have no semantic differences.
* **teflon dir**: *Metadata* and *special objects* are stored in directories named `.teflon` inside the directories where the things are they belong to.
* **config dir**: Configuration for teflon processes are stored in *config dir*s. The exact name and location of the config dir for the process must be set in the `TEFLONCONF` environment variable. There is no command line flag to set it, and Teflon will **refuse to run** without it.
* **metadata**: Teflon has its own way of storing metadata about files or directories. When we dont say otherwise we mean Teflon metadata.
* **embedded metadata**: some file formats have their own way of storing metadata. When metadata is coming from a file directly we refer to it as *file metadata*. 
* **device**: a network attached computer that runs Teflon
* **target**: positional arguments given to the `teflon` command are in *target notation*. Targets are always referring to files and can be traditional ralative or absolute paths or *show-absolute* paths. *Show-absolute* paths start with `//` which refers to the show which the current working directory belongs to. If the command expects *special objects* as targets, then the directory part of the path is extended with the special object's standard directory path. For example if the command expects a prototype `//vfx/Sh_` will be extended to `//vfx/.teflon/proto/Sh_` and then converted to a file-system absolute path.

## Objects

The Teflon primitives are:

* **object**: a file or directory with assigned Teflon metadata represented in memory of a Teflon process
* **special object**: Special objects have special roles in Teflon. Special objects are stored inside the teflon directories. *Prototypes* (`.teflon/proto`), *users* (`.teflon/user`) and *devices* (`.teflon/device`) are all examples of special objects. Special objects can have metadata assigned to them just like normal objects.
* **show**: highest level of administrative unit, similar to a *project* in other systems 
* **sequence**: a group of numbered files that can be handled as one logical entity
* **prototype**: a folder structure the can be used as a template for instantiating objects
* **user**: A file representing a teflon user.
* **device**: A computing device that is somehow involved in the *show*.
* **version**: a saved version of an object

## Operations

* **measurement**: A an object that is not reproducible by synthetic means. For example camera footage or photographs or renderings with missing dependencies.
* **transformation**: A deterministic transformation of one or more object into another objects. Conversions, renderings can be think of as *transformations*.
* **transformer**: A program that can execute a transformation on objects.
* **dependency**: An object that a transformation depends on.
* **share**: A folder shared between devices through the network.
* **pattern**: A criteria that can be matched by files with or without metadata.
* **rule**: A *pattern*-*transformation* pair that can be evaluated automatically.
