The first [CSewSeg segment block](#csewseg-segment-block)'s header is the data of the [CEmbOne](PES-cembone-section) block. If the [PES header](PES-header-section) declares the number of [csewseg_segment_block](#csewseg-segment-block) to be 1, then this block contains only the [csewseg_segment_block](#csewseg-segment-block). If zero then this block would be omitted. But, if greater than one, then additional [headers](#csewseg-header) and [csewseg_segment_blocks](#csewseg-segment-block) are appended within this block.

Type | Bytes | Value | Description
--- | ---: | --- | ---
`u16` | 2 | `7` | Length of following string
`char` | 7 | `"CSewSeg"` | CSewSeg identification
[`csewseg_segment_block`](#csewseg-segment-block) | | | CSewSeg segment block
[`header`](#csewseg-header) | | | CSewSeg header (optional)
[`segment_block`](#csewseg-segment-block) | | | CSewSeg segment block (optional)
... | | | Additional header / segment-block sequences (optional)

#### CSewSeg segment block

Type | Bytes | Value | Description
--- | ---: | --- | ---
[`csewseg_stitch_list`](#csewseg-stitch-list-subsection) | | | CSewSeg stitch list subsection
[`csewseg_color_list`](#csewseg-color-list-subsection) | | | CSewSeg color list subsection

#### CSewSeg stitch list subsection

The CSewSeg stitch list subsection is divided into stitch blocks. The last block does not end with the continuation code `0x8003` and so is 2 bytes shorter than the others. Some files seem to limit the number of stitches to a maximum of 1000 per block, is this required?

Type | Bytes | Value | Description
--- | ---: | --- | ---
`u16` | 2 | `0` \| `1` \| ? | Stitch type where `0` means a normal stitch and `1` means a jump stitch
`u16` | 2 | | Thread index for block + 1
`u16` | 2 | _N_ | Number of following coordinates
[`csewseg_coordinates`](#csewseg-coordinate-subsection) | 4 × _N_ | | CSewSeg coordinate subsection
`u16` | 2 | `0x8003` \| ? | Continuation code where `0x8003` means list continues with another following block, with the last block not having this field at all

#### CSewSeg coordinate subsection

Type | Bytes | Value | Description
--- | ---: | --- | ---
`s16` | 2 | | Stitch x coordinate
`s16` | 2 | | Stitch y coordinate


-#### CSewSeg color list subsection

Type | Bytes | Value | Description
--- | ---: | --- | ---
`u16` | 2 | _N_ | Number of following colors
[`csewseg_color`](#csewseg-color-subsection) | 4 × _N_ | | CSewSeg color subsection

#### CSewSeg color subsection

Type | Bytes | Value | Description
--- | ---: | --- | ---
`u16` | 2 | | Block index where change of thread takes effect, starting from zero
`u16` | 2 | | In PES versions 1 through 4 this is a [PEC thread palette](PEC-thread-palette) index and in versions 5 and 6 this is a [thread index](PES-header-section#color-list-subsection) defined in the [PES header section](PES-header-section)

#### Header
The header for the first block is contained within the [CEmbOne](PES-CEmbOne-section) section. However, if the [PES Header](PES-header-section) specified that there would be more than one CSewSeg object these headers will be appended along with additional stitchgroups.

Type | Bytes | Value | Description
--- | ---: | --- | ---
`u16` | 2 | `7` | Length of following string
`char` | 7 | `"CEmbOne"` | CEmbOne identification
`section` | 40 | | [Block Geometry](PES-object-section#geometry), Extents and Affine Transformation
`u16` | 2 | `1` (typical) | Unknown
`s16` | 2 | | [CSewSeg](PES-CSewSeg-section) x coordinate translation?
`s16` | 2 | | [CSewSeg](PES-CSewSeg-section) y coordinate translation?
`s16` | 2 | | [CSewSeg](PES-CSewSeg-section) width
`s16` | 2 | | [CSewSeg](PES-CSewSeg-section) height
`u8` | 8 | `0` (typical) | Unknown
`u16` | 2 | | [CSewSeg](PES-CSewSeg-section) block count
