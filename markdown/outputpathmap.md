##### OutputPathMap Property (MFSuperSpread - Keigan Grid) {#t382544 .heading5}

The OutputPathMap property defines the raster map resulting from the
SuperSpread operation. Cell values are the direction or directions that
the spread can proceed out of each cell. Cell values corresponding to
the cardinal directions are: E = 1, SE = 2, S = 4, SW = 8, W = 16, NW =
32, N = 64, NE = 128. When the spread can go in more than one direction
out of a cell, the cell value is the sum of the relevant cardinal
direction values. For example, if a spread was possible to the West,
Northwest, and North, the cell value would be 16 + 32 + 64 = 112.

## Syntax {#p35367560 .heading2 fragmentid="5002"}

`object.OutputPathMap`{.monospace}

## Elements {#p35367562 .heading2 fragmentid="321635"}

*object*

Required. The
[MFSuperSpread](mfsuperspread.htm "MFSuperSpread Object (Keigan Grid)"){#h384938
.jumptemplate target="_self"} object.

## DataType {#p35367565 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}.

## Remarks {#p35367567 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
