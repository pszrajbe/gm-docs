##### ResultMap Property (MFRespace - Keigan Grid) {#t382376 .heading5}

The ResultMap property defines the output map which has the same
coverage, origin, and orientation as the input map, but has the new cell
resolution specified by either the
[CellResolution](cellresolution_kg_operationlibs_mfrespaceobject_p.htm "CellResolution Property (MFRespace - Keigan Grid)"){#h385661
.jumptemplate target="_self"} or the
[Ratio](ratio.htm "Ratio Property (MFRespace - Keigan Grid)Property (MFRespace)"){#h385662
.jumptemplate target="_self"} properties. When the cell resolution of
the output map is greater than that of the input map, cell values are
the same as those of the corresponding input map cells. When cell
resolution of the output map is smaller than that of the input map, cell
values are calculated according to the method specified by the
[Average](average.htm "Average Property (MFRespace - Keigan Grid)"){#h385658
.jumptemplate target="_self"} property.

## Syntax {#p35340041 .heading2 fragmentid="5002"}

`object.ResultMap`{.monospace}

## Elements {#p35340043 .heading2 fragmentid="321635"}

*object*

Required. The
[MFRespace](mfrespace.htm "MFRespace Object (Keigan Grid)"){#h384950
.jumptemplate target="_self"} object.

## DataType {#p35340046 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} (read-only).

## Remarks {#p35340048 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
