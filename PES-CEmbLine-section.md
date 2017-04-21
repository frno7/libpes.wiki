Type | Bytes | Value | Description
--- | ---: | --- | ---
`u16` | 2 | `8` | Length of following string
`char` | 8 | `"CEmbLine"` | CEmbLine identification
`section` | ? | [`block_description`](PES-object-section#block-description) |  Block Description
`u16` | 2 | | unknown
`u16` | 2 | | vertex count, number of vertexes to expect.
`section` | count * 4 | | point list.

