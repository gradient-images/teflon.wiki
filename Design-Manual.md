# Teflon Design Manual

Welcome to the Teflon Design Manual. In this document we describe the desired functionalities and usage patterns of Teflon in detail.

## Introduction

Teflon is a file-system level automation framework intended for film and TV post-production pipelines. Teflon provides three basic functionalities which are working in tandem to achieve its goals:

* meta-data management
* file-system based automation
* automatic file sharing across facilities

The most common usage cycle in Teflon can be sketched up as the following steps:

1. Meta-data is assigned to files.
1. Files are processed based on the meta-data.
1. Processed files get transferred to facilities needing them.
1. Facilities sends back files and meta-data.
1. The cycle restarts. 

Usually a Teflon project is configured to have a *central server* with storage and compute capacity assigned to it.

Teflon does not force any workflow on its users, instead it provides useful primitives and tools to build up automated workflows. The Teflon primitives are:

* *object*: a file or folder with assigned Teflon meta-data becomes and object.
* *sequence*: an object that groups multiple files into one logical entity.
* *transformation*: a deterministic transformation of files, like conversation, rendering, etc.
* *transformer*: a program that can execute a transformation on an object.
* *pattern*: a mini-language for matching files and objects.
* *rule*: a *pattern*-*transformation* pair that can be evaluated during *cooking*.
* *device*: a network attached computer that can sync folders with Teflon.
* *share*: a one-way synced folder between devices.
* *template*: a folder structure the can be used to instantiate Teflon objects.
* *version*: a saved version of a Teflon object.

Teflon is implemented in Go as one executable called `teflon`. The `teflon` command has several sub-commands that serve different purposes:

* `meta`: manipulate meta-data on objects.
* `cook`: apply automation rules to objects.
* `share`: start and stop file sharing between devices.
* `make`: create new Teflon objects based on *templates*.
* `xform`: run a *transformation* on a file.
* `mv`: move files with meta-data.
* `cp`: copy files with meta-data.
* `rm`: remove files with meta-data.
* `ln`: link files with meta-data.
* `ls`: list objects and files.
* `serve`: run Teflon as a server process.
* `status`: examine of status of objects.
* `log`: examine Teflon logs.
* `version`: create and retrieve saved versions of objects.
* `control`: control the server process.
* `status`: prints information about the Teflon instance.