##### IsCommonCellRes Method (MFMapList - Keigan Grid) {#t381373 .heading5}

The IsCommonCellRes method returns the [![](arrowright.gif){#i382974
.expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"} value \"True\" when the map
named by the *compareMap* parameter has the same cell resolution as the
maps in the
[MFMapList](mfmaplist.htm "MFMapList Object (Keigan Grid)"){#h383661
.jumptemplate target="_self"} collection.

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Syntax {#p35217246 .heading2 fragmentid="5002"}

`object.IsCommonCellRes(compareMap)`{.monospace}

## Elements {#p35217248 .heading2 fragmentid="321635"}

*object*

Required. The
[MFMapList](mfmaplist.htm "MFMapList Object (Keigan Grid)"){#h383661_2
.jumptemplate target="_self"} object.

*compareMap*

Required. The [MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954
.jumptemplate target="_self"} object defining the map being compared.

## Remarks {#p35217253 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
