##### Delete Method (MFFeature - Grid Analysis) {#t380720 .heading5}

The Delete method deletes the feature record from the database. If the
DeleteFileAlso is \"True,\" all files associated with the feature are
also deleted.

## Syntax {#p34815549 .heading2 fragmentid="5002"}

`object.Delete(DeleteFileAlso)`{.monospace}

## Elements {#p34815551 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (Grid Analysis)"){#h382956
.jumptemplate target="_self"} object

*DeleteFileAlso*

Required. The [![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"} flag indicating whether files
associated with the feature will be deleted.

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p34815557 .heading2 fragmentid="146480"}

Delete will remove the feature from its Study Area table and if
specified, the raster file. The preferred method to delete all pointers
to a give feature is to call
[RemoveMFFeature](removemffeature.htm "RemoveMFFeature Method (MFStudyArea - Grid Analysis)"){#h383159
.jumptemplate
target="_self"}/[RemoveByRef](removebyref.htm "RemoveByRef Method (MFStudyArea - Grid Analysis)"){#h383160
.jumptemplate target="_self"} on the
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951
.jumptemplate target="_self"} object.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
