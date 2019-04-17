In this document we present a folder structure and Teflon configuration for a generic post-production pipeline.

Teflon is a *framework* that allows its users to express project structure and logic freely, so **NOTHING** in this document is mandatory. This is just a reference that can help you start to design your own pipeline configurations, and allowing us the same time to implement Teflon, since it has to be able to execute *this* particular one.

**This document is under heavy development, with frequent updates. If you have questions come and chat with us on [Gitter](https://gitter.im/teflon-ppp/community). If you have remarks, suggestions or ideas, please create an issue.**

## General Naming Conventions

Naming conventions are **recommendations**, they are not mandatory in the sense that the system is designed to handle situations breaking these conventions, and doesn't use these properties for automation. When the time comes we will investigate the possibilities of *enforcing* these conventions, like `gofmt` does with Go source files. 

### Spaces

Spaces in file names are allowed, so it's the user's decision to use them or not. Spaces look much better in graphical user interfaces, but can cause minor escaping headaches on the command line. At the end of the day Teflon's approach toward spaces is that they should not cause any problems, and by using ZSH auto completion we can automate escaping.

### Directory Naming

Directory names that express function instead of identity start with a lowercase letter, and file names that express identity start with uppercase.

### File Naming

The first letter of files doesn't have an implied meaning like directory names, the capitalization of the first letter of files is meaningless.

#### Extensions

File extensions are lowercase and conventionally three characters long.

#### Sequence Numbers

Sequence numbers are preceded with `.` and are **not padded with zeroes**, like in `example.1.tif`. We decided to stick to this simple convention for several reasons. We are confident that frame padding is a solution to a problem that is solvable by other techniques. We use frame padding only to help some dump display algorithms sort the file sequence correctly. By using more sophisticated sort algorithms we can eliminate this necessity, and we gain a lot by this move.

### Cinematic Object Types

* **show**: highest cinematic level, only representing administration
* **series**: a sequence of *films*, abbreviated as `Season` in file names
* **film**: a sequence of *scenes*, abbreviated as `Film` in file names 
* **scene**: a sequence of shots, abbreviated as `Sc` in file names
* **shot**: a camera setting covering a part of a scene, abbreviated as `Sh` in file names
* **take**: a recorded attempt of a *shot*, abbreviated as `Tk` in file names
* **clip**: a continuous segment of a *take*, abbreviated as `Cl` in file names
* **vfx clip**: a continuous segment of a *take* including VFX elements or edits, abbreviated as `Vfx` in file names
* **base**: a *take* that a VFX shot is based on primarily
* **plate**: a visual component of a composition that makes up a shot

Cinematic structures are usually represented by directories in the file-system. For example *shots* are represented by directories named `Sh_<num>`. Usually *shots* reside in a *scene* directory named `Sc_<num>`, but this is not mandatory. For example

#### File and Directory Names of Cinematic Structures

Sometimes we need to identify cinematic structures by a directory hierarchy, while other times we need to identify them by filenames. In this config we use an abbreviation and numbering system to consistently represent cinematic objects both as a hierarchy and in filenames.

Lets say we want to break up our *scene* directories into *shot* directories. The path to a shot will look like: `.../Sc_2/Sh_7`. When we want to make a video rendering of a shot it will be named `Sc_2_Sh_7.mp4`. We always use the same abbreviations, so there is no ambiguity. Basically we just replace the directory separators to underscores.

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
