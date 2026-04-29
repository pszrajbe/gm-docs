##### ResultMap Property (MFRadiate - Keigan Grid) {#t382334 .heading5}

The ResultMap property defines the output map showing zones visible from
the viewing points defined by the
[ViewerMap](viewermap.htm "ViewerMap Property (MFRadiate - Keigan Grid)"){#h385599
.jumptemplate target="_self"} property. Cells that are not visible from
any viewing point have value \"0.\" Cells that correspond to the viewing
points have value \"-1.\" Cells that are visible from one or more
viewing cells have value equal to the number of cells from which they
can be \"seen.\"

## Syntax {#p35335627 .heading2 fragmentid="5002"}

`object.ResultMap`{.monospace}

## Elements {#p35335629 .heading2 fragmentid="321635"}

*object*

Required. The
[MFRadiate](mfradiate.htm "MFRadiate Object (Keigan Grid)"){#h384933
.jumptemplate target="_self"} object.

## DataType {#p35335632 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} (read-only).

## Remarks {#p35335634 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
