##### GetCoordInfo Method (MFArcInfoASCIIInfo - GeoMedia Grid) {#t380823 .heading5}

The GetCoordInfo method returns the coordinate information of an ArcInfo
ASCII\--formatted file, as specified in the file header and by user
input. When the method is invoked, a dialog box appears:

![](383300.gif){#f383300 .embeddedgiffiletemplate height="224"
width="514" vspace="0" hspace="0" align="bottom" border="0"}

The south and west extents, and the magnitude of the cell resolution are
supplied by the file header. The user must enter the units of the cell
resolution and the file name and path for the Coordinate System File
(.csf) that supplies coordinate system information for the ArcINFO ASCII
file.

For more information on Coordinate System Files, see the GeoMedia User
documentation.

## Syntax {#p34861046 .heading2 fragmentid="5002"}

`object.GetCoordInfo`{.monospace}

## Elements {#p34861048 .heading2 fragmentid="321635"}

*object*

Required. The
[MFArcInfoASCIIInfo](mfarcinfoasciiinfo.htm "MFArcInfoASCIIInfo Object (GeoMedia Grid)"){#h383286
.jumptemplate target="_self"} object.

## Remarks {#p34861051 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
