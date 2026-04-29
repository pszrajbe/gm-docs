###### GetCoordInfo Method (MFTiffInfo - GeoMedia Grid) {#t380928 .heading6}

The GetCoordInfo method returns the coordinate information of an
TIFF-formatted file, as specified in the file header, and by user input.
When the method is invoked, a dialog box appears:

![](383439.gif){#f383439 .embeddedgiffiletemplate height="284"
width="497" vspace="0" hspace="0" align="bottom" border="0"}

Raste data files in GeoTIFF format have georeferencing data imbedded in
the file. When the GeoTIFF radio button is selected, the Georeference
details fields are blanked out. However, the user must still supply the
cell resolution units.

![](383440.gif){#f383440 .embeddedgiffiletemplate height="284"
width="497" vspace="0" hspace="0" align="bottom" border="0"}

TIFF files without internal georeferencing data must be accompanied by
both a Coordinate System File (.csf) and a World File (.tfw). The names
and file paths for these files must be entered, as well as the units of
cell resolution.

![](383441.gif){#f383441 .embeddedgiffiletemplate height="284"
width="497" vspace="0" hspace="0" align="bottom" border="0"}

## Syntax {#p34893098 .heading2 fragmentid="5002"}

`object.GetCoordInfo`{.monospace}

## Elements {#p34893100 .heading2 fragmentid="321635"}

*object*

Required. The
[MFTiffInfo](mfxyzinfo.htm "MFXYZInfo Object (GeoMedia Grid)"){#h383293
.jumptemplate target="_self"} object.

## Remarks {#p34893103 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
