##### Create Method (MFTempMap - Keigan Grid) {#t381535 .heading5}

The Create method creates a temporary map having specified dimensions,
location, and data value.

## Syntax {#p35243786 .heading2 fragmentid="5002"}

`object.Create(Rect,ValueType,InitialValue)`{.monospace}

## Elements {#p35243788 .heading2 fragmentid="321635"}

*object*

Required. The
[MFTempMap](mftempmap.htm "MFTempMap Object (Keigan Grid)"){#h383710
.jumptemplate target="_self"} object

*Rect*

Required. The
[MFRectangle](mfrectangle.htm "MFRectangle Object (Keigan Grid)"){#h383707
.jumptemplate target="_self"} object defining the location and extent of
the temporary map.

*ValueType*

Required. The
[MFCellValueType](mfcellvaluetype.htm "MFCellValueType Enumeration (Keigan Grid)"){#h382952
.jumptemplate target="_self"} value specifying the data type of the
cells of the temporary map.

*InitialValue*

The [MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953
.jumptemplate target="_self"} object defining the initial data value of
the cells of the temporary map. The default value is
[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"}.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

## Remarks {#p35243797 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
