## Writing PEC

Once the PES is written the PEC block is needed. It is the same for all versions, including the colors which use the PECThreads. In versions of PES after 4 with the advent of thread descriptions in the header, these color codes are overloaded the loading routine in most software. Most all loaders will use a hybrid of the PES header for the colors, and the PEC block for the color values.

This makes some technically acceptable actions problematic. Two colors could get pigeoned holed to the same PECThread index value but be different colors. The machine will use those colors for the readout, and accept that when a color change happens that it moves to the next needle, but because software like Wilcom will use those values as a thread lookup, you must avoid reusing the same number of a technically different thread. If #17 is the closest color to the first thread, so it calls that 17. And #17 is closest color to the second thread, it should not use #17 again. Technically the PEC file itself could give a thread order 17 17 which means that it has a color change from thread color #17 to thread color #17, which registers as a valid color change and might refer to two different threads, but this should be avoided to be maximally compatible.



## Write PEC Elements

* Write "LA:"
* Write 20 bytes, name, this is typically truncated at 8 characters, padded with space (0x20)
* Write 1 byte, 0x0D
* Write 12 bytes, 12 copies of 0x20
* Write 1 byte, 0xFF
* Write 1 byte, 0x00
* Write 1 byte, 0x06, Graphics size information.
* Write 1 byte, 0x26, Graphics size information.
* Write 12 bytes, 0x20, 12 spaces.
* Write 1 byte, #Color_Changes, (n) number of color changes.
* Write n bytes, #Index Color each change.
* Write (463-n) spaces, that is to say pad color changes to 463 in total.
(This is 512 bytes from the start of the PEC FILE)
* Write 2 bytes, 0x00 0x00, two bytes of zeros.
* Write 3 bytes, (NOTE: 3 bytes) position of graphics offset value. (20 + PEC_ENCODE)
* Write 1 byte: 0x31
* Write 1 byte: 0xFF
* Write 1 byte: 0xF0
* Write 2 bytes, Width.
* Write 2 bytes, Height.
* Write 2 bytes, 0x01E0
* Write 2 bytes, 0x01B0
* Write 2 bytes BIGENDIAN 0x9000 - minX
* Write 2 bytes BIGENDIAN 0x9000 - minY
* Write Pec Encoded stitches.
* Write Graphics Objects.

### Write Pec Encoded Stitches.
Though it might be technically right and there are documents with mixed length stitches, if the X or Y is long form they both should be, just as both X and Y get flagged for jumps and trims. It's unknown which of these are technically valid and on which machines.

#### Stitch
Pec stitches are encoded in short form and long form.
Short form stitches are 2 bytes. X, Y.
These are 7 bit signed integers.
0b0???????, 0b0???????

If the topmost bit is set, the next byte is also read as part of the coordinate:
0b1---????_???????? the topmost nibble is command data, and the bottom 12 bits are coordinate data.

#### Jump 
Jumps are long form stitches with the command bit for Jump set.
0b0001????_????????

#### Trim
Trim commands are long form stitches with the command bit for Trim set.
0b0010????_????????

#### Color Change:
Write 1 byte: 0xfe
Write 1 byte: 0xb0
Write 1 byte: 2, 1, 2, 1, 2, 1... alternating back and forth.

#### END
Write 1 byte: 0xFF

### Write Graphics
* 1 copy of blank.
* N copies of blank. (where N is the number of colors used).

#### Blank Graphics:

(byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00,
(byte) 0xF0, (byte) 0xFF, (byte) 0xFF, (byte) 0xFF, (byte) 0xFF, (byte) 0x0F,
(byte) 0x08, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x10,
(byte) 0x04, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x20,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x02, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x40,
(byte) 0x04, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x20,
(byte) 0x08, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x10,
(byte) 0xF0, (byte) 0xFF, (byte) 0xFF, (byte) 0xFF, (byte) 0xFF, (byte) 0x0F,
(byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00, (byte) 0x00

