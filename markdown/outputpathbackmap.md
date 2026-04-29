##### OutputPathBackMap Property (MFSuperSpread - Keigan Grid) {#t382543 .heading5}

The OutputPathBackMap property defines a raster map resulting from the
SuperSpread operation. Cell values indicate the direction from which the
spread has come into the cell. Possible values are E = 1, SE = 2, S = 4,
SW = 8, W = 16, NW = 32, N = 64, NE = 128. If , for example, the spread
has come to the cell from the cell to the Southwest, the output value
for that cell would be 8.

## Syntax {#p35367550 .heading2 fragmentid="5002"}

`object.OutputPathBackMap`{.monospace}

## Elements {#p35367552 .heading2 fragmentid="321635"}

*object*

Required. The
[MFSuperSpread](mfsuperspread.htm "MFSuperSpread Object (Keigan Grid)"){#h384938
.jumptemplate target="_self"} object.

## DataType {#p35367555 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}.

## Remarks {#p35367557 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
