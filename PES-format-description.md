The PES format is a [machine embroidery](https://en.wikipedia.org/wiki/Machine_embroidery) file format for [Brother Industries](https://en.wikipedia.org/wiki/Brother_Industries) and [Bernina International](https://en.wikipedia.org/wiki/Bernina_International) series of embroidery machines, among others. PES files contain sewing coordinates for stitches and corresponding thread colors.

The PEC format is embedded within the PES format, and so the same sewing coordinates are represented twice in two different formats.

## Unknown parts

Several parts of the PES format remain unknown and are not properly described in this wiki. If you happen to understand these parts and is happy to contribute, please do!

Some concepts would also need to be explained in more detail. For example under what circumstances the [affine transformation](PES-header-section#affine-transform-subsection) matrix in the [CEmbOne section](PES-CEmbOne-section) is applied.

## Basic types

All integer and floating point numbers are stored in [little-endian](https://en.wikipedia.org/wiki/Endianness#Little-endian) byte order unless otherwise noted.

Type | Bytes |Description
--- | ---: | ---
`char` | 1 | [ASCII](https://en.wikipedia.org/wiki/ASCII) text (not `NUL` terminated)
`u8` | 1 | 8 bit unsigned integer
`u16` | 2 | 16 bit unsigned integer
`s16` | 2 | 16 bit signed integer in stitch coordinate space (`1` represents 0.1 millimeters)
`u32` | 4 | 32 bit unsigned integer
`f32` | 4 | 32 bit [single-precision floating-point number](https://en.wikipedia.org/wiki/Single-precision_floating-point_format)

## Sections

Section sizes are often variable in length and therefore many parts cannot be located at a fixed byte offset. PES versions 1 through 4 have a fixed predefined [PEC thread palette](PEC-thread-palette) of 64 threads. PES versions 5 and 6 replace this with configurable threads.

Section | Description
--- | ---
[Header](PES-header-section) | Format id, version, name, colors, etc.
[CEmbOne](PES-CEmbOne-section) | Coordinate transformation matrix, etc.
[CSewSeg](PES-CEmbOne-section#csewseg-section) | Stitch sewing coordinates, etc.
[CEmbCirc](PES-CEmbCirc-section) | Unknown
[CEmbRect](PES-CEmbRect-section) | Unknown
[CEmbLine](PES-CEmbLine-section) | Unknown
[CEmbPunch](PES-CEmbPunch-section) | Unknown
[CSewFigSeg](PES-CSewFigSeg-section) | Unknown
[CLetter](PES-CLetter-section) | Unknown
[CEmbNText](PES-CEmbNText-section) | Unknown
[PEC](PEC-section) | Embedded PEC format
