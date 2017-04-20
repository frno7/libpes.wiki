The CEmbOne section is always 73 bytes in size.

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
`u16` | 2 | `0xFFFF` (typical) | Unknown
`u16` | 2 | `0` (typical) | Unknown
