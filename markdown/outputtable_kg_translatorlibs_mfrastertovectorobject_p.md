##### OutputTable Property (MFRasterToVector - Keigan Grid) {#t382800 .heading5}

The OutputTable property defines the ADO record set of information about
the vectorized features, created when the
[Execute](execute_kg_translatorlibs_mfrastertovectorobject_m.htm "Execute Method (MFRasterToVector - Keigan Grid)"){#h386304
.jumptemplate target="_self"} method is used. The record set contains
cell data values, the IDs of the graphic list created when the raster
map is vectorized, the number of raster cells in each raster map zone,
and the text associated with each raster map zone (where a raster map
zone is defined as all cells in a raster map having the same data
value).

## Syntax {#p35396625 .heading2 fragmentid="5002"}

`object.OutputTable`{.monospace}

## Elements {#p35396627 .heading2 fragmentid="321635"}

*object*

Required. The
[MFRasterToVector](mfrastertovector.htm "RasterToVector Object (Keigan Grid)"){#h385991
.jumptemplate target="_self"} object.

## DataType {#p35396630 .heading2 fragmentid="417352"}

Recordset.

## Remarks {#p35396632 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
