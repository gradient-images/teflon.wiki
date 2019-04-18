In this document we present a folder structure and Teflon configuration for a generic post-production pipeline.

Teflon is a *framework* that allows its users to express project structure and logic freely, so **NOTHING** in this document is mandatory. This is just a reference that can help you start using Teflon, or to design your own pipeline configuration. At the same time this configuration helps us to implement Teflon, since the system has to be able to execute *this* particular one.

All that said Teflon do have some logic hard wired into the system. This document may mention these Teflon specific properties, but it wont discuss them in detail. Plese refer to the [Design Proposal](../Design-Proposal) for those details.

**This document is under heavy development, with frequent updates. If you have questions come and chat with us on [Gitter](https://gitter.im/teflon-ppp/community). If you have remarks, suggestions or ideas, please create an issue.**

## The Workflow

In this section we describe the workflow we want aid with this configuration. This workflow is a somewhat general workflow for live action films with considerable VFX shots in it. The basic workflow consists of the following steps:

0. Assigning cinematic metadata to dailies based on the clapperboard.
0. Renaming camera files to mirror the clapperboard data.
0. Convert dailies to the review and edit formats.
0. Transfer edit and review files to concerned parties.
0. Get XML file containing the edit decisions with flags on VFX shots.
0. Based on the XML create cinematic objects and convert necessary clips to VFX format.
0. Convert versions of VFX shots to review and edit formats and transfer them to concerned parties.
0. When XML's state is close enough to final comform it for grading.
0. When grading is finished master the film, and create delivery formats.

One of the main goals of teflon to make this workflow as flexible as possible: a change in the edit list must cause minimal hardship for the artist working on the shots. This goal is achieved by automated tools and conventions that the users must understand.

## General Naming Conventions

Naming conventions are **recommendations**, they are not mandatory in the sense that the system is designed to handle situations breaking these conventions, and doesn't use these properties for automation logic. 

### Spaces

Spaces in file names are allowed, so it's the user's decision to use them or not. Spaces look better in graphical user interfaces, but can cause minor escaping headaches on the command line. Teflon's approach toward spaces is that they should not cause any problems, and by using ZSH auto completion the user can automate escaping on the command line easily.

### Directory Names

Directory names that express **function** start with a **lowercase** letter, and directory names that express **identity** start with **uppercase**.

### File Names

The first letter of files doesn't have an implied meaning like directory names, the capitalization of the first letter of files is meaningless.

#### Sequence Numbers

Sequence numbers are preceded with `.` and are **not padded with zeroes**, like in `example.1.tif`. We decided to stick to this simple convention for several reasons. We are confident that frame padding is a solution to a problem that is solvable by other techniques. We use frame padding only to help some dump display algorithms sort the file sequence correctly. By using more sophisticated sort algorithms we can eliminate this necessity, and we gain a lot by this move.

#### Extensions

File extensions are lowercase and conventionally three characters long. Please use the canonical extensions, since the configuration is using them as a hint of the file type.

#### Versions

Versions signatures are always at the end of the base filename before the sequence number and/or the file extension. Version numbers are integer numbers preceded with a lowercase `v`. Version signatures can have a note appended after the version number. The following is a list of valid versions of objects:

```
Sc_4_Sh_3_Vfx_1_v1_scetch.mp4
Sc_4_Sh_3_Vfx_1_v2_still_not_there.mp4
Sc_4_Sh_3_Vfx_1_v3_almost.1234.exr
Sc_4_Sh_3_Vfx_1_v4.mp4
```

For further discussion of versioning mechanics please read the [Versioning](#versioning) section.

## Object Types

The proto directory is at `$SHOW/asset/proto`, and all types are declared there.

### Cinematic Types

* **film**: a sequence of *scenes*, abbreviated as `Film` in file names 
* **series**: a sequence of *films*, abbreviated as `Season` in file names
* **scene**: a sequence of shots, abbreviated as `Sc` in file names
* **shot**: a camera setting covering a part of a scene, abbreviated as `Sh` in file names
* **take**: a recorded attempt of a *shot*, abbreviated as `Tk` in file names
* **clip**: a continuous segment of a *take*, abbreviated as `Cl` in file names
* **vfx clip**: a continuous segment of a *take* including VFX elements or edits, abbreviated as `Vfx` in file names
* **base**: a *take* that a VFX shot is based on primarily
* **plate**: a visual component of a composition that makes up a shot

Cinematic structures are usually represented by directory structures in the file-system. For example a *scene* is represented by a directory named `Sc_<id>`, while *shots* belonging to the scene are directories in it with a name like `Sc_<id>`. This is not mandatory, it's only a convention, but it makes life much easier.

#### File vs. Directory Names

This config uses a naming convention that allows the user to express cinematic identities both as file-system structures and as names of single files. For example a shot in the show hierarchy may look like `$SHOW/Sc_4/Sh_2`, while in a file name belonging to the shot it will read `Sc_4_Sh_2_...`. Basically we simply replace the directory separators to underscores.

### Other Types

**asset**: digital assets for the underlying structures
**in**: incoming files
**out**: outgoing files
**proto**: prototypes
**edit**: editing related files, like XMLs and edit reference videos
**dailies**: dailies of the underlying structure
**still**: still images for the underlying structure

## Project Structure

### The Show Root

The show root has the *type* `show`. This is the highest level of administration. It has four visible directories in it: `in`, `out`, `asset` and `show`. `tree -L 1 .` in the show root of a newly created directory will look like this:

```
.
├── asset
├── in
├── out
└── show
```

* `asset`: Directory for the digital assets of the project, like show prototypes, dailies, still images, etc. 
* `in`: Directory for incoming files. If someone is getting a file, he or she may not already know where it exactly belongs, so he or she can put it here. It's a shared responsibility of the show's contributors to *not* reference files from this directory, but move the files where they belong instead, and reference them from there.
* `out`: Directory for outgoing files of the show.
* `show`: Directory for the cinematic objects composing the show. If a show is a film then the type of this folder will be set correspondingly.

### Other prototypes

#### In Asset Directory

* `dailies`: camera footage from the shooting
* `script`: scripts and journals of the show and the shooting
* `edit`: editing data of the show
* `still`: still images
* `app`: application specific assets

#### In Cinematic Entities

* `comp`: composition files, like Nuke or Fusion scripts
* `cgi`: 3d scene files, like Houdini or Maya scenes
* `plate`: plates of the cinematic entity referenced by the compositions
* `camera`: camera data

## Versioning

Teflon currently does not provide a native versioning facility, instead it uses a set of conventions to let the user save states of objects.