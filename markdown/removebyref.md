##### RemoveByRef Method (MFStudyArea - GeoMedia Grid) {#t380781 .heading5}

The RemoveByRef method, when given the unique ID of a feature in the
[MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (GeoMedia Grid)"){#h382956
.jumptemplate target="_self"} collection and a Boolean value, removes
the feature associated with the ID from the collection, and, when the
Boolean value is \"True,\" also deletes any files associated with the
feature.

## Syntax {#p34850726 .heading2 fragmentid="5002"}

`object.RemoveByRef(RefID,DeleteFileAlso)`{.monospace}

## Elements {#p34850728 .heading2 fragmentid="321635"}

*object*

Required. The
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (GeoMedia Grid)"){#h382951
.jumptemplate target="_self"} object

*RefId*

Required. The [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} ID of the feature to be removed.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*DeleteFileAlso*

Required. A [![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"} value indicating whether or not
to delete files associated with the feature.

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p34850736 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
