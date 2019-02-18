In this document we describes the common flow of media files in a Teflon managed post-production pipeline.

## 1. Formats

There are a several file formats that can represent moving pictures digitally. They all have different strengths and weaknesses, and because of this we use more than one in a practical post-production pipeline. For different purposes we use different formats. 

### Camera Footage

Most of today's cinematic cameras can output unprocessed sensor data into RAW files and/or high quality compressed video. Usually every camera vendor has it's own RAW format, like R3D for RED or ARRIRAW for Arri cameras. The video format they can record into is usually some high bandwidth intraframe codec.

The formats that we support for camera footage are:

* Arri: **ARRIRAW**, **ProRes**
* RED: **R3D**, ProRes, **DNxHD**
* Blackmagicdesign: **Blackmagic RAW**, ProRes

For scanned film we use the intermediate representation directly.

### Intermediate Representation

In Teflon the intermediate format is a digital representation of the recorded or generated footage which is lossless, is in RGB color space, has equeal or more definition than the original footage. We endorse the use of OpenEXR which allows a modern linear workflow, but dpx can also play the role of the intermediate representation.

The formats that we support for the intermediate representation are:

* Recommended: **OpenEXR**
* Legacy: **DPX**

### Editing Format

Digital editing needs a fairly compact size, so that multiple video tracks could be played back at real-time, and very fast random access of different parts of the footage.

For editing we support:

* DNxHD
* ProRes

### Online Review Format

The representation for online review must be as small as possibble, but needs to have enough definition for decision making.

For online reviewing we support:

* H.264

### Other formats

In theory Teflon is file format agnostic, and Teflon can convert into other file formats until they are supported by the underlying tools like *ffmpeg* and *oiiotool, but in practice supporting more file formats for the *main roles* discussed above, would cause testing and usability problems overhead, that we want to avoid. We are trying to concentrate on the most important and practical use cases.

## 2. Tools

In a similar fashion to file formats, Teflon is tool agnostic. In theory every tool with a no-nonsense command line interface can be easily integrated into a Teflon workflow, but we only concentrate on some of the most popular and useful tools available for free.

1. FFmpeg (`ffmpeg`)
1. OpenImageIO (`oiio`)
1. REDline (`redline`)
1. ARRIRAW Converter (`arc`)

### Sequence to sequence

Handled by `oiio`. This mostly happens in relation to VFX and grading.

### Sequence to video

Handled by `ffmpeg`. If the image format or some features are not handled by `ffmpeg`, `oiio` can be used to preprocess the sequence into an appropriate form.

### Video to sequence

Handled by `ffmpeg` and `oiio` in tandem since `ffmpeg` does not support writing exr images.

### Video to video

Handled by `ffmpeg`. This mostly happens in relation to editing and sound.

### RAW to video, and RAW to sequence

Handled by `redline` and `arc`.
