##### Create Method (MFMap - Keigan Grid) {#t381389 .heading5}

The Create method creates a new .*mfm* file with values specified by the
method parameters.

## Syntax {#p35218030 .heading2 fragmentid="5002"}

`object.Create(Rect,ValueType,CellResolution,Units,InitialValue)`{.monospace}

## Elements {#p35218032 .heading2 fragmentid="321635"}

*object*

Required. The [MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954
.jumptemplate target="_self"} object.

*Rect*

An
[MFRectangle](mfrectangle.htm "MFRectangle Object (Keigan Grid)"){#h383707
.jumptemplate target="_self"} object that defines the dimensions and
coordinate location of the new map. Default values are Top = 0, Left =
0, Bottom = 499, Right = 499.

*ValueType*

An
[MFCellValueType](mfcellvaluetype.htm "MFCellValueType Enumeration (Keigan Grid)"){#h382952
.jumptemplate target="_self"} value that defines the cell value type of
the map. The default is *mfFloat*.

*CellResolution*

An
[MFDistance](mfdistance.htm "MFDistance Object (Keigan Grid)"){#h382980
.jumptemplate target="_self"} object that defines the cell resolution of
the map. The default properties are Magnitude = 1 and Units = *mfNone*.

*Units*

An
[MFLinearUnits](mflinearunits.htm "MFLinearUnits Enumeration (Keigan Grid)"){#h383496
.jumptemplate target="_self"} value that defines the units of the map
data values. The default is *mfNone*.

*InitialValue*

The [MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953
.jumptemplate target="_self"} object that defines the initial data value
of all cells in the new map. The default property is *IsVoid* =
\"True.\"

## Remarks {#p35218045 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
