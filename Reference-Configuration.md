In this document we present a folder structure and Teflon configuration for a generic post-production pipeline.

Teflon is a *framework* that allows its users to express project structure and logic freely, so **NOTHING** in this document is mandatory. This is just a reference that can help you start to design your own pipeline configurations, and allowing us the same time to implement Teflon, since it has to be able to execute *this* particular one.

**This document is under heavy development, with frequent updates. If you have questions come and chat with us on [Gitter](https://gitter.im/teflon-ppp/community). If you have remarks, suggestions or ideas, please create an issue.**

## General Naming Conventions

Naming conventions are **recommendations**, in this configuration they are not mandatory in the sense that the system is designed to handle situations breaking these conventions, and doesn't use these properties for automation. When the time comes we will investigate the possibilities of *enforcing* these conventions, like `gofmt` does with Go source files. 

### Spaces

Spaces in file names are allowed, so it's the user's decision to use them or not. Spaces look much better in graphical user interfaces, but can cause minor escaping headaches on the command line. At the end of the day Teflon's approach toward spaces is that they should not cause any problems, and by using ZSH auto completion we can automate escaping.

### Directory Naming

Directory names that has the same *main role* independently to their location start with a lowercase letter. For example every shot directory has a `comp` directory in it, and it always used for holding compositions for a given shot. In other words it has a shared meaning that says: *this is the directory to look for composition files*. If a directory is named `tif`, it *means* that this directory holds image files in tiff format. On the other hand a directory named `Tif` is a directory that holds information *about* the tif format itself.

On the other hand directory names starting with an uppercase letter refer to directories containing one-off objects. For example a directory called `Sc001` holds files for *scene number one*. Other projects can have directories with the exact same name, but they will refer to a different entities.

The differentiate the two kinds are not always straightforward. The rule of thumb is, that if a name occurs *literally* in an *automation rule* it probably starts with a lowercase letter.

### File Naming

The first letter of files doesn't have an implied meaning like *directory* names, the capitalization of the first letter of *files* is meaningless.

#### Extensions

File extensions are lowercase, like in `example.tif`.

#### Sequence Numbers

Sequence numbers are preceded with `.` and are not padded, like in `example.1.tif`. While it is trivial to set up a project wide padding scheme, we decided to stick to this simpler convention for several reasons. We see frame padding as a solution to a problem that is solvable by other techniques.

#### Cinematic Structures

This configuration uses a *scene-shot-take* based naming convention which is inherited from the slate, which means that the configuration will work best if this naming practice is followed during the shooting already. A *full name* referring to a take looks like `Sc_27_Sh_4_T_192`. 

## Project Structure

### Cinematic Objects

* **show**: highest cinematic level, only representing administration
* **series**: a sequence of *films*
* **film**: a sequence of *scenes*, abbreviated as `Fl` in file names 
* **scene**: a sequence of shots, abbreviated as `Sc` in file names
* **shot**: a camera setting covering a part of a scene, abbreviated as `Sh` in file names
* **take**: a recorded attempt of a *shot*, abbreviated as `Tk` in file names
* **clip**: a continuous segment of a *take*, abbreviated as `Cl` in file names
* **base**: a *take* that a shot is based on primarily
* **plate**: a visual component of a composition that makes up a shot

Cinematic objects are usually represented by directories in the file-system. For example *shots* are represented by directories named `Sh_<num>` usually under a *scene* directory named `Sc_<num>`.

### The Project Root

In this configuration a project root has the following structure:

* `in`: directory, incoming files
* `out`: directory, outgoing files
* `asset`: digital assets of the project

### Directory Names