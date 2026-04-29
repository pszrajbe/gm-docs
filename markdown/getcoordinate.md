##### GetCoordinate Method (MFMapView - Keigan Grid) {#t381800 .heading5}

The GetCoordinate method calculates the cell row/column coordinates from
the screen coordinates and returns an
[MFPoint](mfpoint.htm "MFPoint Object (Keigan Grid)"){#h382996
.jumptemplate target="_self"} object. The method can be used with the
MouseDown and MouseUp events to determine the cell in which these events
took place.

## Syntax {#p35257692 .heading2 fragmentid="5002"}

`object.GetCoordinate(x,y)`{.monospace}

## Elements {#p35257694 .heading2 fragmentid="321635"}

*object*

Required. The
[MFMapView](mfmapview.htm "MFMapView Object (Keigan Grid)"){#h384640
.jumptemplate target="_self"} object.

**x**

OLE_XPOS_PIXELS. The screen X coordinate.

**y**

OLE_YPOS_PIXELS. The screen Y coordinate.

## Remarks {#p35257701 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
