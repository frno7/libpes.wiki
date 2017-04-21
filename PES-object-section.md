#### Geometry
Type | Bytes | Value | Description
 --- | ---: | --- | ---
`u16` | 2 | `7` | Length of following string
`char` | 7 | `"CEmbOne"` | CEmbOne identification
[`extents`](PES-object-section#extents) | 16 | | extents, the hitbox for the particular object.
[`affine_transform`](PES-object-section#affine-transform) | 24 | | Affine transform

#### extents
The distinction between these two copies of the same data is currently unknown.

Type | Bytes | Value | Description
 --- | ---: | --- | ---
`s16` | 2 | | left
`s16` | 2 | | top
`s16` | 2 | | right
`s16` | 2 | | bottom
`s16` | 2 | | leftPosition
`s16` | 2 | | topPosition
`s16` | 2 | | rightPosition
`s16` | 2 | | bottomPosition


#### Affine-transform

And affine transformation is 9 floating points, usually stored as 6 (because the other three are always 0,0,1). It's a matrix by which any series of affine [geometric operations](https://www.youtube.com/watch?v=vQ60rFwh2ig) namely scaling, skewing, and transforming can be performed in a single calculation for any number of points. We should usually just use the identity matrix.

Type | Bytes | Value | Description
--- | ---: | --- | ---
`f32` | 4 | `1.0f` (identity) | Row 1 column 1, scale X, of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
`f32` | 4 | `0.0f` (identity) | Row 2 column 1, skew Y, of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
`f32` | 4 | `0.0f` (identity) | Row 1 column 2, skew X, of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
`f32` | 4 | `1.0f` (identity) | Row 2 column 2, scale Y, of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
`f32` | 4 | `0.0f` (identity) | Row 1 column 3, transform X, of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
`f32` | 4 | `0.0f` (identity) | Row 2 column 3, transform Y, of [affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) matrix
