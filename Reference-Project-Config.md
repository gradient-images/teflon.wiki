In this document we present a folder structure and Teflon configuration for a generic post-production pipeline.

Teflon is a *framework* that allows its users to express project structure and logic freely, so **NOTHING** in this document is mandatory. This is just a reference that can help to start design your own pipeline, and helping us to design the framework, since Teflon has to be able to execute *this* particular one.

**This document is under development. If you have questions come chat with us on [Gitter](https://gitter.im/teflon-ppp/community). If you have remarks, suggestions or ideas, please create an issue.**

## General Naming Conventions

### Directory Naming

Directory names that has the same *main role* independently to their location start with a lowercase letter. For example every shot directory has a `comp` directory in it, and it always used for holding compositions for a given shot. In other words it has a shared meaning that tells the users: *this is the directory to look for composition files*. If a directory is named `tif`, it *means* that this directory holds image files in tiff format. On the other hand a directory named `Tif` is a directory that holds information *about* the tif format.

On the other hand directory names starting with an uppercase letter refer to directories containing a one-off objects. For example a directory called `Sc001` can hold files for *scene number one*. Other projects can have a directory with the exact same name, but it refers to a different entity, with a different *main role*.

The distinction between this two kinds are not always straightforward. The rule of thumb is, that if a name occurs literaly in a *automation rule* it probably starts with lowercase.

### File Naming

The first letter of files doesn't have an implied meaning like directory names, the capitalization of the first letter  is meaningless.

#### Extensions

File extensions are lowercase, like in `example.tif`.

#### Sequence Numbers

Sequence numbers are preceded with `.` and are not padded, like in `example.1.tif`. While it is trivial to set up a project wide padding scheme, we decided to stick to this simpler convention for several reasons.