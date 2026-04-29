##### FillPolygons Method (MFCells - Keigan Grid) {#t381137 .heading5}

The FillPolygon method draws and fills the polygons specified by the
Polygons argument. All cells making up the polygon have the data value
specified by the Value argument. If a polygon is completely contained by
another polygon it is considered to be a \"hole\" and is ignored.

![](383805.gif){#f383805 .embeddedgiffiletemplate height="200"
width="400" vspace="0" hspace="0" align="bottom" border="0"}

## Syntax {#p35174640 .heading2 fragmentid="5002"}

`object.FillPolygons(Polygons,Value,Clipping)`{.monospace}

## Elements {#p35174642 .heading2 fragmentid="321635"}

*object*

Required. The
[MFCells](mfcells.htm "MFCells Object (Keigan Grid)"){#h383683
.jumptemplate target="_self"} object.

*Polygons*

The
[MFPolyList](mfpolylist.htm "MFPolyList Object (Keigan Grid)"){#h383704
.jumptemplate target="_self"} object defining the vertices and
location(s) of the polygon(s).

*Value*

The [MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953
.jumptemplate target="_self"} object giving the data value of the cells
making up the polygon.

*Clipping*

The
[MFRectangle](mfrectangle.htm "MFRectangle Object (Keigan Grid)"){#h383707
.jumptemplate target="_self"} object defining the allowable extent and
location of the polygon.

## Remarks {#p35174651 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
