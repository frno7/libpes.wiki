The first 12 bytes of the header section are common to all versions. PES versions 1 through 4 have a fixed predefined [PEC thread palette](PEC-thread-palette) of 64 threads. PES versions 5 and 6 replace this with configurable threads.

Type | Bytes | Value | Description
--- | ---: | --- | ---
`char` | 4 | `"#PES"` | Identification
`char` | 4 | `"0001"` \| `"0020"` \| `"0030"` \| `"0040"` \| `"0050"` \| `"0060"` | Version 1, 2, 3, 4, 5 or 6
`u32` | 4 | | Absolute [PEC section](PEC-section) byte offset

#### Version 1 header section

Type | Bytes | Value | Description
--- | ---: | --- | ---
`char` | 4 | `"#PES"` | Identification
`char` | 4 | `"0001"` | Version 1
`u32` | 4 | | Absolute [PEC section](PEC-section) byte offset
`u16` | 2 | `0` \| `1` \| ? | Unknown
`u16` | 2 | `1` (typical) | Unknown
`u16` | 2 | `1` (typical) | Unknown
`u16` | 2 | `0xFFFF` (typical) | Unknown
`u16` | 2 | `0` (typical) | Unknown

#### Version 2 header section

Type | Bytes | Value | Description
--- | ---: | --- | ---
`char` | 4 | `"#PES"` | Identification
`char` | 4 | `"0020"` | Version 2
`u32` | 4 | | Absolute [PEC section](PEC-section) byte offset
[`hoop_size`](#hoop-size-subsection) | 4 | | Hoop size
`u16` | 2 | | Unknown, sewing area?
`u16` | 2 | | Unknown, design page background color?
`u16` | 2 | | Unknown, design page foreground color?
`u16` | 2 | | Unknown, show grid?
`u16` | 2 | | Unknown, with axes?
`u16` | 2 | | Unknown, snap to grid?
`u16` | 2 | | Unknown, grid interval?
`u16` | 2 | | Unknown, P9 curves?
`u16` | 2 | | Unknown, optimize entry-exit points?
`u16` | 2 | `0xFFFF` (typical) | Unknown
`u16` | 2 | `0` (typical) | Unknown

#### Version 3 header section

Type | Bytes | Value | Description
--- | ---: | --- | ---
`char` | 4 | `"#PES"` | Identification
`char` | 4 | `"0030"` | Version 3
`u32` | 4 | | Absolute [PEC section](PEC-section) byte offset
`u16` | 2 | `1` (typical) | Unknown
`u8` | 1 | `0x30` (typical) | Unknown
`u8` | 1 | `0x31` \| `0x32` \| ? | Unknown
[`hoop_size`](#hoop-size-subsection) | 4 | | Hoop size
`u16` | 2 | | Unknown, sewing area?
`u16` | 2 | | Unknown, design page background color?
`u16` | 2 | | Unknown, design page foreground color?
`u16` | 2 | | Unknown, show grid?
`u16` | 2 | | Unknown, with axes?
`u16` | 2 | | Unknown, snap to grid?
`u16` | 2 | | Unknown, grid interval?
`u16` | 2 | | Unknown, P9 curves?
`u16` | 2 | | Unknown, optimize entry-exit points?
`u16` | 2 | `0xFFFF` (typical) | Unknown
`u16` | 2 | `0` (typical) | Unknown

#### Version 4 header section

Type | Bytes | Value | Description
--- | ---: | --- | ---
`char` | 4 | `"#PES"` | Identification
`char` | 4 | `"0040"` | Version 4
`u32` | 4 | | Absolute [PEC section](PEC-section) byte offset
`u16` | 2 | `1` (typical) | Unknown
`u8` | 1 | `0x30` (typical) | Unknown
`u8` | 1 | `0x31` \| `0x32` \| ? | Unknown
[`description_strings`](#description-strings-subsection) | | | Description strings
`u8` | 2 | `0` (typical) | Unknown
[`hoop_size`](#hoop-size-subsection) | 4 | | Hoop size
`u16` | 2 | `0` (typical) | Unknown, sewing area?
`u16` | 2 | `7` (typical) | Unknown, design page background color?
`u16` | 2 | `19` (typical) | Unknown, design page foreground color?
`u16` | 2 | `0` \| `1` \| ? | Unknown, show grid?
`u16` | 2 | `1` (typical) | Unknown, with axes?
`u16` | 2 | `0` \| `1` \| ? | Unknown, snap to grid?
`u16` | 2 | `100` (typical) | Unknown, grid interval?
`u8` | 1 | `1` (typical) | Unknown
`u8` | 7 | `0` (typical) | Unknown
`u16` | 2 | `1` (typical) | Unknown
`u16` | 2 | `0xFFFF` (typical) | Unknown
`u16` | 2 | `0` (typical) | Unknown

#### Version 5 header section

Type | Bytes | Value | Description
--- | ---: | --- | ---
`char` | 4 | `"#PES"` | Identification
`char` | 4 | `"0050"` | Version 5
`u32` | 4 | | Absolute [PEC section](PEC-section) byte offset
`u16` | 2 | `1` (typical) | Unknown
`u8` | 1 | `0x30` (typical) | Unknown
`u8` | 1 | `0x31` \| `0x32` \| ? | Unknown
[`description_strings`](#description-strings-subsection) | | | Description strings
`u16` | 2 | `0` (typical) | Unknown, optimize hoop change?
[`hoop_size`](#hoop-size-subsection) | 4 | | Hoop size
`u16` | 2 | `0` (typical) | Unknown, sewing area?
`u16` | 2 | `7` (typical) | Unknown, design page background color?
`u16` | 2 | `19` (typical) | Unknown, design page foreground color?
`u16` | 2 | `0` \| `1` \| ? | Unknown, show grid?
`u16` | 2 | `1` (typical) | Unknown, with axes?
`u16` | 2 | `0` \| `1` \| ? | Unknown, snap to grid?
`u16` | 2 | `100` (typical) | Unknown, grid interval?
`u8` | 1 | `1` (typical) | Unknown
`u8` | 4 | `0` (typical) | Unknown
[`affine_transform`](#affine-transform-subsection) | 24 | | Affine transform
`u8` | 6 | `0` (typical) | Unknown
[`color_list`](#color-list-subsection) | | | Color list subsection
`u16` | 2 | `1` (typical) | Unknown
`u16` | 2 | `0xFFFF` (typical) | Unknown
`u16` | 2 | `0` (typical) | Unknown

#### Version 6 header section

Type | Bytes | Value | Description
--- | ---: | --- | ---
`char` | 4 | `"#PES"` | PES Identification
`char` | 4 | `"0060"` | Version 6
`u32` | 4 | | Absolute [PEC section](PEC-section) byte offset
`u16` | 2 | `1` (typical) | Unknown
`u8` | 1 | `0x30` (typical) | Unknown
`u8` | 1 | `0x31` \| `0x32` \| ? | Unknown
[`description_strings`](#description-strings-subsection) | | | Description strings
`u16` | 2 | `0` (typical) | Unknown, optimize hoop change?
`u16` | 2 | `0` (typical) | Unknown, design page is custom?
[`hoop_size`](#hoop-size-subsection) | 4 | | Hoop size
`u16` | 2 | `0` (typical) | Unknown, sewing area?
`u16` | 2 | `200` (typical) | Unknown
`u16` | 2 | `200` (typical) | Unknown
`u16` | 2 | `100` (typical) | Unknown
`u16` | 2 | `100` (typical) | Unknown
`u16` | 2 | `100` (typical) | Unknown
`u16` | 2 | `7` (typical) | Unknown, design page background color?
`u16` | 2 | `19` (typical) | Unknown, design page foreground color?
`u16` | 2 | `0` \| `1` \| ? | Unknown, show grid?
`u16` | 2 | `1` (typical) | Unknown, with axes?
`u16` | 2 | `0` (typical) | Unknown, snap to grid?
`u16` | 2 | `15` \| `100` \| ? | Unknown, grid interval?
`u8` | 1 | `1` (typical) | Unknown
`u8` | 4 | `0` (typical) | Unknown
[`affine_transform`](#affine-transform-subsection) | 24 | | Affine transform
`u8` | 6 | `0` (typical) | Unknown
[`color_list`](#color-list-subsection) | | | Color list subsection
`u16` | 2 | `1` (typical) | Unknown
`u16` | 2 | `0xFFFF` (typical) | Unknown
`u16` | 2 | `0` (typical) | Unknown

#### Hoop size subsection

Type | Bytes | Value | Description
--- | ---: | --- | ---
`u16` | 2 | | Hoop width [millimeter]
`u16` | 2 | | Hoop height [millimeter]

#### Description strings subsection

Type | Bytes | Value | Description
--- | ---: | --- | ---
`u8` | 1 | S1 | Length of following string
`char` | S1 | | Design string
`u8` | 1 | S2 | Length of following string
`char` | S2 | | Category string
`u8` | 1 | S3 | Length of following string
`char` | S3 | | Author string
`u8` | 1 | S4 | Length of following string
`char` | S4 | | Keywords string
`u8` | 1 | S5 | Length of following string
`char` | S5 | | Comments string

#### Affine transform subsection

Type | Bytes | Value | Description
--- | ---: | --- | ---
`f32` | 4 | `1.0f` (identity) | Row 1 column 1 of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
`f32` | 4 | `0.0f` (identity) | Row 2 column 1 of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
`f32` | 4 | `0.0f` (identity) | Row 1 column 2 of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
`f32` | 4 | `1.0f` (identity) | Row 2 column 2 of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
`f32` | 4 | `0.0f` (identity) | Row 1 column 3 of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
`f32` | 4 | `0.0f` (identity) | Row 2 column 3 of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix

#### Color list subsection

Type | Bytes | Value | Description
--- | ---: | --- | ---
`u16` | 2 | | Number of following color subsections
[`color`](#color-subsection) | | | Color subsections

#### Color subsection

Type | Bytes | Value | Description
--- | ---: | --- | ---
`u8` | 1 | S1 | Length of following string
`char` | S1 | `"336"` \| `"575"` \| etc. | Color code
`u8` | 1 | `0 ` – `255` | Red component of [RGB color model](https://en.wikipedia.org/wiki/RGB_color_model)
`u8` | 1 | `0 ` – `255` | Green component of [RGB color model](https://en.wikipedia.org/wiki/RGB_color_model)
`u8` | 1 | `0 ` – `255` | Blue component of [RGB color model](https://en.wikipedia.org/wiki/RGB_color_model)
`u8` | 1 | `0` (typical) | Unknown
`u8` | 1 | `0xA` \| `0xB` \| ? | Color type?
`u8` | 3 | `0` (typical) | Unknown
`u8` | 1 | S2 | Length of following string
`char` | S2 | `"17"` \| `"21"` \| etc. | [PEC thread palette](PEC-thread-palette) index?
`u8` | 1 | S3 | Length of following string
`char` | S3 | `"Isacord 40"` \| etc. | Thread type
`u8` | 1 | `0` (typical) | Unknown
