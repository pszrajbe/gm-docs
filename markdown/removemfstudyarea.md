##### RemoveMFStudyArea Method (MFConnection - Grid Analysis) {#t380681 .heading5}

The RemoveMFStudyArea method removes from the collection the Study Area
matching the name given by the AreaName parameter. When the removal is
successful, a \"True\" is returned to the caller; when the removal is
unsuccessful, a \"False\" is returned.

## Syntax {#p34780214 .heading2 fragmentid="5002"}

`object.RemoveMFStudyArea(AreaName,DeleteFileAlso)`{.monospace}

## Elements {#p34780216 .heading2 fragmentid="321635"}

*object*

Required. The
[MFConnection](mfconnection.htm "MFConnection Object (Grid Analysis)"){#h382982
.jumptemplate target="_self"} object

*AreaName*

Required. The character [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} naming the Study Area.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

*Delete FileAlso*

Required. The [![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"} value indicating whether to
remove any
[MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (Grid Analysis)"){#h382956
.jumptemplate target="_self"} objects associated with the Study Area.

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p34780223 .heading2 fragmentid="146480"}

When the DeleteFileAlso parameter is \"True,\" any
[MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (Grid Analysis)"){#h382956_2
.jumptemplate target="_self"} objects associated with the Study Area are
also removed.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
