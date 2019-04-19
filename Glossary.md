Welcome to the Teflon Glossary! Film post-production has its own lingo which is not always without ambiguities. This document tries to define the terms used in the [Desing Proposal](Design-Proposal) and the [Reference Configuration](Reference-Configuration). Terms written in *italics* in these documents are probably defined here.

## General Terms

* **directory**, **folder**: file-system structures capable of holding other *files* and *directories*. The terms *directory* and *folder* are interchangeable, they have no semantic differences.
* **metadata**: Teflon metadata. Teflon has its own way of storing metadata somewhat independently of the directory or file the data belongs to. When we dont qualify otherwise we refer to Teflon metadata.
* **embedded metadata**: some file formats have their own way of storing metadata. When metadata is coming from a file directly we refer to it as *file metadata*. 
* **device**: a network attached computer that runs Teflon

## Objects

The Teflon primitives are:

* **object**: a file or directory with assigned Teflon metadata represented in memory of a Teflon process
* **show**: highest level of administrative unit, similar to a *project* in other systems 
* **sequence**: a group of numbered files that can be handled as one logical entity
* **prototype**: a folder structure the can be used as a template for instantiating objects
* **version**: a saved version of an object

## Operations

* **measurements**: Measurements are files that are not reproducible by synthetic means.
* **transformation**: a deterministic transformation one or more files to another file or files. Conversions, renderings can be think of as *transformations*.
* **transformer**: a program that can execute a transformation on objects
* **dependency**: files that a transformation's output depends on
* **tglob**: Teflon globbing syntax
* **share**: a one-way synced folder between devices
* **pattern**: a criteria that can be matched by files with or without metadata
* **rule**: a *pattern*-*transformation* pair that can be evaluated automatically
