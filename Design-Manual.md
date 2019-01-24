# Teflon Design Manual

Welcome to the Teflon Design Manual. In this document we document the desired functionalities and usage patterns of Teflon.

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

Teflon does not force any workflow on its users, instead it provides useful primitives and tools to build up automated workflows. Teflon is implemented in Go as one executable called `teflon`. The `teflon` command has several sub-commands that serve different purposes:

* `meta`: manipulate meta-data on objects.
* `cook`: apply rules to objects.
* `share`: start and stop file sharing between devices.
* `xform`: run a *transformation* on a file.
* `mv`: move files with meta-data.
* `cp`: copy files with meta-data.
* `rm`: remove files with meta-data.
* `make`: create new Teflon objects.
* `ls`: list objects.
* `serve`: run Teflon as a server process.

