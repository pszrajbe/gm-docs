##### ShowSelection Method (MFMapView - Keigan Grid) {#t381804 .heading5}

The ShowSelection method moves the display so that the selected object
or objects or raster cell or cells appear in the visible portion of the
window. When the Center parameter is \"True\" the selected object(s) or
cell(s) appear in the center of the visible portion of the window;
otherwise the display is moved only enough to make the object(s) or
cell(s) visible.

## Syntax {#p35257972 .heading2 fragmentid="5002"}

`object.ShowSelection(Center)`{.monospace}

## Elements {#p35257974 .heading2 fragmentid="321635"}

*object*

Required. The
[MFMapView](mfmapview.htm "MFMapView Object (Keigan Grid)"){#h384640
.jumptemplate target="_self"} object.

*Center*

Required. When this [![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"} value is \"True,\" the selected
object(s) or cell(s) are centered in the display.

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p35257979 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
