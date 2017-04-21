The CEmbOne section is always 73 bytes in size. The data within the object is identical to the data for the appended headers of addition [CSewSeg](PES-CSewSeg-section) objects. The data here is the header information for the first (and often only) group within that section.

Type | Bytes | Value | Description
--- | ---: | --- | ---
`u16` | 2 | `7` | Length of following string
`char` | 7 | `"CEmbOne"` | CEmbOne identification
`section` | 64 | | [CSewSeg Header](PES-CSewSeg-section#header)
