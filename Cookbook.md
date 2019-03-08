## 1. FFmpeg recepies

### General option notes

* `-hide_banner` : removes the banner from the beginning of output
* `-y` : answers yes to overwrite questions
* `-g N` : keyframe every `N`th keyframes
* `-start_number`: use this if a sequence numbering does not start at 0
* `-ss`: fast seek into the file in seconds, use it before the `-i` it refers to
* `-t`: length of conversion in seconds

### Get metadata

```shell
ffprobe -hide_banner video_file.mov
```

### Get codec options

```shell
ffmpeg -h encoder=hevc_nvenc
```

### Converting sequence to VP9

#### One pass, keyframe-every frame

```shell
ffmpeg -i input.%06d.tif -r:v 24 -c:v libvpx-vp9 -g 1 -crf 23 -b:v 2000k output.webm
```

#### Two pass

```shell
ffmpeg -i test_sequence.%06d.tif -r:v 24 -c:v libvpx-vp9 -pass 1 -b:v 8000K -g 6 -crf 11 -threads 8 -speed 2 \
  -tile-columns 6 -frame-parallel 1 \
  -an -f webm /dev/null && \
ffmpeg -i test_sequence.%06d.tif -r:v 24 -c:v libvpx-vp9 -pass 2 -b:v 8000K -g 6 -crf 11 -threads 8 -speed 2 \
  -tile-columns 6 -frame-parallel 1 -auto-alt-ref 1 -lag-in-frames 25 \
  -c:a libopus -b:a 64k -f webm test_video.webm
```

### Converting sequence to H264 with Nvidia GPU

```shell
ffmpeg -i test_sequence_%06d.tif -c:v h264_nvenc -preset slow -b:v 8M -g 6 test_video.mp4
```

### Converting EXR sequence to H264

#### SW encoding

```shell
ffmpeg -apply_trc iec61966_2_1 -i input_%06d.exr output.mp4
```

#### HW encoding on Nvidia GPU

```shell
ffmpeg -apply_trc iec61966_2_1 -i input_%06d.exr -pix_fmt yuv420p \
    -c:v h264_nvenc -preset slow -b:v 8M -g 6 output.mp4
```

### Slicing Video Files

#### With fast seek

```shell
ffmpeg -ss 16.333333 -i test_video.mov \
    -t 7.083333 test_sequence.%06d.tif
```

## OpenImageIO Recepies

### Getting image info in XML

```shell
oiiotool --info:format=xml -v test_image.jpg
```

### Converting temporary TIF sequence from EXR

```shell
oiiotool -v test_sequence_%06d.exr \
    --colorconvert linear sRGB -ch R,G,B -d uint8 --compression none \
    -o /tmp/teflon_arena/test_sequence_%06d.tif
```