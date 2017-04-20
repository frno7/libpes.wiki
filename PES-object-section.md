## Geometry
Type | Bytes | Value | Description
 --- | ---: | --- | ---
 `u16` | 2 | `7` | Length of following string
 `char` | 7 | `"CEmbOne"` | CEmbOne identification
`s16` | 2 | | Minimum x coordinate in [CSewSeg](PES-CSewSeg-section) section
`s16` | 2 | | Minimum y coordinate in [CSewSeg](PES-CSewSeg-section) section
`s16` | 2 | | Maximum x coordinate in [CSewSeg](PES-CSewSeg-section) section
`s16` | 2 | | Maximum y coordinate in [CSewSeg](PES-CSewSeg-section) section
`s16` | 2 | | Minimum x coordinate in [CSewSeg](PES-CSewSeg-section) section (repeated?)
`s16` | 2 | | Minimum y coordinate in [CSewSeg](PES-CSewSeg-section) section (repeated?)
`s16` | 2 | | Maximum x coordinate in [CSewSeg](PES-CSewSeg-section) section (repeated?)
`s16` | 2 | | Maximum y coordinate in [CSewSeg](PES-CSewSeg-section) section (repeated?)
[`affine_transform`](PES-object-section#affine-transform) | 24 | | Affine transform

#### Affine-transform

Type | Bytes | Value | Description
--- | ---: | --- | ---
`f32` | 4 | `1.0f` (identity) | Row 1 column 1 of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
`f32` | 4 | `0.0f` (identity) | Row 2 column 1 of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
`f32` | 4 | `0.0f` (identity) | Row 1 column 2 of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
`f32` | 4 | `1.0f` (identity) | Row 2 column 2 of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
`f32` | 4 | `0.0f` (identity) | Row 1 column 3 of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
`f32` | 4 | `0.0f` (identity) | Row 2 column 3 of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
