Welcome to the Teflon Glossary! Film post-production has its own lingo which is not always without ambiguities. This document tries to define the terms used in the [Desing Proposal](Design-Proposal) and the [Reference Configuration](Reference-Configuration). Terms written in *italics* in these documents are probably defined here.

## General Terms

* **directory**, **folder**: file-system structures capable of holding other *files* and *directories*. The terms *directory* and *folder* are interchangeable, they have no semantic differences.
* **sequence**, **file sequence**: a set of files in the same directory sharing the same file-name and extension, only differing in a numerical index. The index is the last syntactically separable number in the file name.
* **metadata**: Teflon metadata. Teflon has its own way of storing metadata somewhat independently of the directory or file the data belongs to. When we dont qualify otherwise we refer to Teflon metadata.
* **file metadata**: some file formats have their own way of storing metadata. When metadata is coming from a file directly we refer to it as *file metadata*. 

## Objects

The Teflon primitives are:

* **show**: highest level of administrative unit, similar to a *project* in other systems 
* **object**: a file or directory with assigned Teflon metadata
* **sequence**: a group of numbered files that can be handled as one logical entity
* **transformation**: a deterministic transformation one or more files to another file or files. Conversions, renderings can be think of as *transformations*.
* **transformer**: a program that can execute a transformation on objects
* **dependency**: files that a transformation's output depends on
* **pattern**: a criteria that can be matched by files with or without metadata
* **rule**: a *pattern*-*transformation* pair that can be evaluated automatically
* **device**: a network attached computer that runs Teflon
* **share**: a one-way synced folder between devices
* **prototype**: a folder structure the can be used as a template for instantiating objects
* **version**: a saved version of an object

