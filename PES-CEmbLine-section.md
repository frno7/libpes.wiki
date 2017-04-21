Type | Bytes | Value | Description
--- | ---: | --- | ---
`u16` | 2 | `8` | Length of following string
`char` | 8 | `"CEmbLine"` | CEmbLine identification
`section` | ? | [`block_description`](PES-object-section#block-description) |  Block Description
`u16` | 2 | | unknown
`u16` | 2 | | vertex count, number of vertexes to expect.
`section` | count * 8 | | series of vertexes.


#### Point List
Type | Bytes | Value | Description
--- | ---: | --- | ---
`u16` | 2 | | p1
`u16` | 2 | | p2
`u16` | 2 | | p3
`u16` | 2 | | type