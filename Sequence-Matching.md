In film post-production numbered file sequences are rather common because they can be very useful in certain situations.

Teflon introduces a new sequence matching syntax called Sequence Expressions. Its purpose is to let users easily address slices of file sequences. Here are the main design goals of the syntax:

* easy to learn and use
* concise and intuitive
* deterministic floating point arithmetic, can address files with negative and fractional indexes
* relative indexing from the first and the last file
* time based indexing with support of embedded timecode
* usable to address frames in video files

## Basics

Most of the places where we can reference a file, we can also reference a file sequence. The sequence operator is the '#' character:

* image.#.ext
* other_image_#.ext
* #.ext
* #

This basic expressions will match any file witch has a number on the marked position. The number can be integer of float, negative or positive, this simple expression will match it. In practice it means, that this is the form that people will use in most of their time.

Note that while there is a way to override file number formatting usually the default formatting is set in a configuration file on the project or site level, so there is no need to deal with it just when it differs from the default.

## Ranges and Single Files

If we want to select a range of files we use the range operator '..':

* image_#1..100#.ext
* file_#-25..33#.ext   (negative numbers work as expected)
* image_#50#.ext   (single frame without a range operator)

Note that we have to close the sequence expression with another '#'.

Ranges can be open on one, or even both ends. We compose open ranges by simply omitting one or both sides of the range expression:

* image_#25..#.ext   (from frame 25 to the last frame)
* image_#..100#.ext   (up to frame 100)
* image_#..#.ext   (the whole sequence, same as a single '#')

Note that the system has to know where the sequence start and/or ends in order to accept open ranges. For example it's perfectly okay to use a open sequence against a file sequence since the existing files define the start and end positions. On the other hand it's usually not acceptable to use open sequences when generating new files, since there is no way to stop the generation.

## Lists

From ranges and singles we can compose lists with the list operator ',':

* file_#1,3,5,7,9#.ext
* file_#1..10,91..100#.ext   (the first and the last ten file of 1..100)

## A bit more advanced topics

### Stepping

Sometimes you may want to select just every second or third file from a sequence. For this purpose there is the step operator 'x':

* file_#1..100x2#.ext
* file_#..x3#.ext   (every third frame)
* file_#1..100x-1#.ext   (reverses the order)
* file_#100..1#.ext   (also reverses the order)
* file_#100..1x2#.ext   (every second in reverse order)

Note, that we have two ways of reversing a sequence, by setting the stepping to a negative number, and by swapping the from-to pair. 

### Relative frames

Sometimes you may address the first or last couple of files from a sequence. The relative operator 'r' does just that. A negative index means that we want to count from the end:

* file_#..r25#.ext   (first 25 files)
* file_#r-25..#.ext   (last 25 files)
* file_#r25..r-25#.ext   (cut 25 frames from both ends)

## Advanced topics

### Multiple sequences in one file definition

Say that we need to address the first frame of some sequences in some numbered directories:

* dir_#/subdir/seq_#r1#.ext   (first frame of every sequence in the numbered directories)
* dir_#5..10#/subdir/seq_#.ext   (the whole sequences of dir 5 to 10)

Note that the expression parser processes every path element separately, so it doesn't confuses single sequence operators and open-close pairs. But if we would like to use two sequence expression in the same path element, we have to avoid single '#'s and double them:

* film/scene#1-3#_take##/task#

### Matching strings

We can use the standard unix globs mixed with sequence definitions, but since sequence definitions are evaluated by the qPipe tools, we can not mix them on the command line without quoting them:

* fo?ba?_badger_*   (okay, since there is no sequence def)
* foobar_badger_#   (okay, since there are no globs)
* foo?ar_*_#   (!!! not okay on the cli since the shell won't match anything cause of the '#')
* "foo?ar_*_#"   (okay, all the matching is made by qPipe)

Note, that this problem only exists on the command line. Other UI's are free of this limitation. If we prefer, we can also use '%' instead of '*' without tedious quoting.

## Rare situations

### Dash protection

