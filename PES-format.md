The PES format is a [machine embroidery](https://en.wikipedia.org/wiki/Machine_embroidery) file format for [Brother Industries](https://en.wikipedia.org/wiki/Brother_Industries) and [Bernina International](https://en.wikipedia.org/wiki/Bernina_International) series of embroidery machines, among others.

PES files contain at their core two different parts for two completely different purposes. The PES part contains the design information for Brother's own software, PE-DESIGN and data which only Brother's software reads or cares about. And the PEC part contain the design name, colors, embroidery machine commands, and graphics. These are all intended for the embroidery machine. Since the PEC block is the same in all versions so that it's always backwards compatible with the hardware of the Brother and Bernina embroidery machines, software tends to only read that data and turns those commands into line segments.

PES version 1. The only blocks contained within the format were the [CEmbOne] and [CSewSeg] blocks. These blocks contain the affine transformation data for the position data, and the position data. These can be grouped in a few different ways but they only ever contain sewing segment information. So within PES version one we end up with two copies of the same data in each of their respective blocks.

Later versions of PES have higher level objects which contain vector shapes and information about how these are filled when it renders. If a PES version 6 design, for example, contained a circle object. The PES block would have a [CEmbRect] object only. The PEC block would have all the commands for the machine to sew that according to the pathing chosen by the instance that saved the .pes file. The reason for this is if PE-DESIGN loses the information it used to generate the PEC data namely that it was a rectangle at this specific location it becomes impossible to do operations like change the spacing between the scanlines within the rectangle, because after reloading the file all the program would have access to are the line segments; losing the shape makes rerendering that shape with a different fill density impossible.

## Unknown parts

Several parts of the PES format remain unknown and are not properly described in this wiki. If you happen to understand these parts and are happy to contribute, please do!

Some concepts would also need to be explained in more detail. For example under what circumstances the [affine transformation](PES-header-section#affine-transform-subsection) matrix in the [CEmbOne section](PES-CEmbOne-section) is applied.

## Basic types

All integer and floating point numbers are stored in [little-endian](https://en.wikipedia.org/wiki/Endianness#Little-endian) byte order unless otherwise noted.

Type | Bytes |Description
--- | ---: | ---
`char` | 1 | [ASCII](https://en.wikipedia.org/wiki/ASCII) text (not `NUL` terminated)
`u8` | 1 | 8 bit unsigned integer
`u16` | 2 | 16 bit unsigned integer
`s16` | 2 | 16 bit signed integer in stitch coordinate space where `1` represents 0.1 millimeters
`u32` | 4 | 32 bit unsigned integer
`f32` | 4 | 32 bit [single-precision floating-point number](https://en.wikipedia.org/wiki/Single-precision_floating-point_format)

## Sections

Section sizes are often variable in length and therefore many parts cannot be located at a fixed byte offset.

Section | Description
--- | ---
[Header](PES-header-section) | Format id, version, name, colors, etc.
[CEmbOne](PES-CEmbOne-section) | Coordinate transformation matrix, etc.
[CSewSeg](PES-CSewSeg-section) | Stitch sewing coordinates, etc.
[CEmbCirc](PES-CEmbCirc-section) | Unknown
[CEmbRect](PES-CEmbRect-section) | Unknown
[CEmbLine](PES-CEmbLine-section) | Unknown
[CEmbPunch](PES-CEmbPunch-section) | Unknown
[CSewFigSeg](PES-CSewFigSeg-section) | Unknown
[CLetter](PES-CLetter-section) | Unknown
[CEmbNText](PES-CEmbNText-section) | Unknown
[PEC](PEC-section) | Embedded PEC format
