##### RemoveStudyAreaByRef Method (MFConnection - GeoMedia Grid) {#t380682 .heading5}

The RemoveStudyAreaByRef method removes from the collection the Study
Area at the key specified by the RefID parameter. When the removal is
successful, a \"True\" is returned to the caller; when the removal is
unsuccessful, a \"False\" is returned.

## Syntax {#p34799413 .heading2 fragmentid="5002"}

`object.RemoveStudyAreaByRef(RefID,DeleteFileAlso)`{.monospace}

## Elements {#p34799415 .heading2 fragmentid="321635"}

*object*

Required. The
[MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982
.jumptemplate target="_self"} object

*RefID*

Required. The [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} Study Area ID.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*Delete FileAlso*

Required. The [![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"} value indicating whether to
remove any
[MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (GeoMedia Grid)"){#h382956
.jumptemplate target="_self"} objects associated with the Study Area.

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p34799422 .heading2 fragmentid="146480"}

When the DeleteFile Also parameter is \"True,\" any
[MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (GeoMedia Grid)"){#h382956_2
.jumptemplate target="_self"} objects associated with the Study Area are
also removed.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
