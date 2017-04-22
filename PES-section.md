The sections within PES are properly modular. They either occur or they do not occur. They occur in the same order, and changing this order will cause a crash.

Within the PES section of the PES format we have only three elements. The [header](PES-header-section), a [control code](PES-section#ControlCodes), and [blocks](PES-section#Blocks).

The [header](PES-header-section) differs based on the version. The header, like blocks, is followed by the control code. If there are no blocks then the controlcode 0x000 0x00000 is used and the reading of the file terminates. If there are blocks following that, we get 0xFFFF 0x0000. The final block is always terminated as 0x0000 0x0000.

#### Control Codes

If a format does not know how large it is or whether particular elements exist or not it cannot know whether there's more data. And since there's a [PEC section](PEC-section) appended to the end of these files, it's impossible to know where they end without some form of control code (or paying attention to where the pec-seek value says and deciding the PES section is the rest of the code before that).

Type | Bytes | Value | Description
--- | ---: | --- | ---
`u16` | 2 | `0xFFFF` \| `0x0000`| Control Code: continue, stop.
`u16` | 2 | `0x0000` | Same in either control code.

Each section is terminated with a control sequence of either 0xFFFF 0x0000 (CONTINUE) or 0x0000 0x0000 (END). If, for example, the header is the only element it will end with 0x0000 0x0000.

The 0x0000 0x0000 control code means the file needs to stop reading; the file is over. If the control code is 0xFFFF 0x0000 then it should continue reading. If the header declares there are zero stitch blocks but the control code says continue reading it will throw an error. If the header declares there is 1 section within the CEmbOne/CSewSeg block but the control code is 0x0000 0x0000 (even if the expected data is there) it will throw an error.

#### Blocks

Type | Bytes | Value | Description
--- | ---: | --- | ---
`u16` | 2 | `n` | Length of following string
`char` | n | `section_name` | Section identification
`section` | `variable` | | data depends on the block type

All sections contain 2 bytes of data before their names to declaring the length of the name. So CEmbRect is 8 digits so it has a u16 8, before the letters "CEmbRect" but CSewSeg has 7 digits so it that name is declared with u16 7. So if we have a CEmbRect section we will have a 0xFFFF 0x0000 to say continue reading from the previous block or the header, 08 00 (little endian value 8) to say we have 8 characters in the name, then "CEmbRect" to declare the section.

Section sizes are often variable in length, owing to the number of points in various sections etc. So exact byte offsets cannot be given, but they can be broken into sets of discrete objects within themselves.

Section | Description
--- | ---
[Header](PES-header-section) | Format id, version, name, colors, etc.
[CEmbOne](PES-CEmbOne-section) | Coordinate transformation matrix, etc.
[CSewSeg](PES-CSewSeg-section) | Stitch sewing coordinates, etc.
[CEmbCirc](PES-CEmbCirc-section) | Oval objects.
[CEmbRect](PES-CEmbRect-section) | Rounded rectangle
[CEmbLine](PES-CEmbLine-section) | Unknown
[CEmbPunch](PES-CEmbPunch-section) | Unknown
[CSewFigSeg](PES-CSewFigSeg-section) | Unknown
[CLetter](PES-CLetter-section) | Unknown
[CEmbNText](PES-CEmbNText-section) | Unknown
