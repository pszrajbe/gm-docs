##### DrawPolyLine Method (MFCells - Keigan Grid) {#t381135 .heading5}

The DrawPolyLine method draws a sequence of connected line segments.
When the starting and ending points do not coincide, the figure is
called an open polygon. When the starting and ending points coincide,
the figure is called a closed polygon. All cells making up the polygon
have the data value specified by the method.

![](383802.gif){#f383802 .embeddedgiffiletemplate height="68"
width="279" vspace="0" hspace="0" align="bottom" border="0"}

## Syntax {#p35174528 .heading2 fragmentid="5002"}

`object.DrawPolyLine(Polygon,Value,Clipping)`{.monospace}

## Elements {#p35174530 .heading2 fragmentid="321635"}

*object*

Required. The
[MFCells](mfcells.htm "MFCells Object (Keigan Grid)"){#h383683
.jumptemplate target="_self"} object.

*Polygon*

The [MFPolygon](mfpolygon.htm "MFPolygon Object (Keigan Grid)"){#h383703
.jumptemplate target="_self"} object defining the vertices and location
of the polygon.

*Value*

The [MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953
.jumptemplate target="_self"} object giving the data value of the cells
making up the polygon.

*Clipping*

The
[MFRectangle](mfrectangle.htm "MFRectangle Object (Keigan Grid)"){#h383707
.jumptemplate target="_self"} object defining the allowable extent and
location of the polygon.

## Remarks {#p35174539 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
