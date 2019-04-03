In this document we present a folder structure and Teflon configuration for a generic post-production pipeline.

Teflon is a *framework* that allows its users to express project structure and logic freely, so **NOTHING** in this document is mandatory. This is just a reference that can help you start to design your own pipeline configurations, and allowing us the same time to implement Teflon, since it has to be able to execute *this* particular one.

**This document is under heavy development, with frequent updates. If you have questions come and chat with us on [Gitter](https://gitter.im/teflon-ppp/community). If you have remarks, suggestions or ideas, please create an issue.**

## General Naming Conventions

Naming conventions are **recommendations**, in this configuration they are not mandatory in the sense that the system is designed to handle situations breaking these conventions, and doesn't use these properties for automation. When the time comes we will investigate the possibilities of *enforcing* these conventions, like `gofmt` does with Go source files. 

### Spaces

Spaces in file names are allowed, so it's the user's decision to use them or not. Spaces look much better in graphical user interfaces, but can cause minor escaping headaches on the command line. At the end of the day Teflon's approach toward spaces is that they should not cause any problems, and by using ZSH auto completion we can automate escaping.

### Directory Naming

Directory names that express function instead of identity start with a lowercase letter, and file names that express identity start with uppercase.

### File Naming

The first letter of files doesn't have an implied meaning like *directory* names, the capitalization of the first letter of *files* is meaningless.

#### Extensions

File extensions are lowercase, like in `example.tif`.

#### Sequence Numbers

Sequence numbers are preceded with `.` and are not padded, like in `example.1.tif`. While it is trivial to set up a project wide padding scheme, we decided to stick to this simpler convention for several reasons. We see frame padding as a solution to a problem that is solvable by other techniques.

#### Cinematic Structures

This configuration uses a *scene-shot-take* based naming convention which is inherited from the slate, which means that the configuration will work best if this naming practice is followed during the shooting already. A *full name* referring to a take looks like `Sc_27_Sh_4_T_192`. 

## Project Structure

### Cinematic Entities

* **show**: highest cinematic level, only representing administration
* **series**: a sequence of *films*
* **film**: a sequence of *scenes*, abbreviated as `Fm` in file names 
* **scene**: a sequence of shots, abbreviated as `Sc` in file names
* **shot**: a camera setting covering a part of a scene, abbreviated as `Sh` in file names
* **take**: a recorded attempt of a *shot*, abbreviated as `Tk` in file names
* **clip**: a continuous segment of a *take*, abbreviated as `Cl` in file names
* **vfx clip**: a continuous segment of a *take* including vfx elements or edits, abbreviated as `Vfx` in file names
* **base**: a *take* that a shot is based on primarily
* **plate**: a visual component of a composition that makes up a shot

Cinematic objects are usually represented by directories in the file-system. For example *shots* are represented by directories named `Sh_<num>` usually under a *scene* directory named `Sc_<num>`.

#### File and Directory Names of Cinematic Entities

Sometimes we need to identify cinematic entities in a directory hierarchy, while sometimes we need to identify them in filenames. In this config we use an abbreviation and numbering system to consistently represent cinematic objects both as a hierarchy and as filenames. For example we want to break our *scene* directories into *shot* directories. The path to a shot will look like: $SHOT/Sc_2/Sh_7. When we want to make a video rendering of a shot it will be named `Sc_2_Sh_7.mp4`. We always use the same abbreviations, so there is no ambiguity. Basically we just change the directory separators to underscores.

### The Show Root

In this configuration a project root has the following structure:

* `teflon`: Administrative information, a *show* is an administration unit, so the presence of this directory indicates that the parent directory holding `teflon` is the *show root*. Some behavior regarding this directory is hardwired into teflon, but the actual name can be overridden by configuration.
* `in`: Directory for incoming files. If someone is getting a file, I doesn't already knows where it exactly belongs can put it here. It's a shared responsibility of the show contributors to *not* reference files from this directory, but move the files where they belong instead, and reference them from there. Directories below the show root in the file hierarchy can have their own `in` directories, and they can be configured to propagate upwards.
* `out`: Directory for outgoing files of the show. Also can appear on lower levels too with upward propagation.
* `asset`: Directory for the digital assets of the project. Also can appear on lower levels too especially in cinematic entities. Upward propagation is even more useful in this case.

### Special Directory Names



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
