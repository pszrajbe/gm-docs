##### HasErrors Method (MFDatabase - GeoMedia Grid) {#t380700 .heading5}

The HasErrors method checks, and if any errors have occurred during the
most recent operation, returns \"True.\"

## Syntax {#p34804888 .heading2 fragmentid="5002"}

`object.HasErrors`{.monospace}

## Elements {#p34804890 .heading2 fragmentid="321635"}

*object*

Required. The
[MFDatabase](mfdatabase.htm "MFDatabase Object (GeoMedia Grid)"){#h382991
.jumptemplate target="_self"} object

## Remarks {#p34804893 .heading2 fragmentid="146480"}

The value of HasErrors reflects the most recent operation in
[MFSupport](mfsupportlibrary.htm "MFSupport Library Overview"){#h383100
.jumptemplate target="_self"} only. Use the Errors function to get the
actual error codes and messages.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
