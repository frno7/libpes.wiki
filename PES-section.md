The sections within PES are properly modular. They either occur or they do not occur. They occur in the same order, and changing this order will cause PE-design to crash.

Within the PES section of the PES format we have only three elements. [Header](PES-header-section), a [ControlCode](PES-section#ControlCodes), and [Blocks](PES-section#Blocks).

The [Header](PES-header-section) differs based on the version. The header, like blocks, is followed by the control code. If there are no blocks then the controlcode 0x00000000 is used and the reading of the file terminates. If there are blocks following that, we get 0xFFFF0000. The final block is always terminated as 0x00000000.

#### Blocks

Type | Bytes | Value | Description
--- | ---: | --- | ---
`u16` | 2 | `n` | Length of following string
`char` | n | `section_name` | Section identification
`section` | `variable` | | data depends on the block type

#### Control Codes

Type | Bytes | Value | Description
--- | ---: | --- | ---
`u32` | 4 | `0xFFFF0000` \| `0x00000000`| Control Code: continue, stop.

Each section is terminated with a control sequence of either 0xFFFF0000 (CONTINUE) or 0x00000000 (END). If, for example, the header is the only element it will end with 00000000.


### Overview

This means whatever parsing the file needs to stop reading the file is over. If the control code is FF00 then it should continue reading. If the header declares there are zero stitch blocks but the control code says continue reading it will throw an error. If the header declares there is 1 section within the CEmbOne/CSewSeg block but the control code is 00000000 (even if that data is there) it will throw an error.

All sections contain 2 bytes of data before their names to declaring the length of the name. So CEmbRect is 8 digits so it has a u16 8, before the letters "CEmbRect" but CSewSeg has 7 digits so it that name is declared with u16 7. So if we have a CEmbRect section we will have a FF00 (to say we should continue reading), 08 00 (to say we have 8 digits in the name), then CEmbRect to declare the section.

Section sizes are often variable in length, owing to the number of points in various sections etc. So exact byte offsets cannot be given, but they can be broken into sets of discrete objects within themselves.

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

