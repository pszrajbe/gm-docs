##### RasterizeVector Method (RasterConversion - GeoMedia Grid) {#t380620 .heading5}

The RasterizeVector method rasterizes GeoMedia features that fall
spatially within the specified Study Area (studyArea) into an in-memory
MFMap object.

## Syntax {#p34450033 .heading2 fragmentid="5002"}

`object.RasterizeVector(inputRecordset, indexFieldName, studyArea, pointCollisionHandlingType, progressIndicator)`{.monospace}

## Elements {#p34450035 .heading2 fragmentid="321635"}

*object*

Required. The
[RasterConversion](rasterconversion_object.htm "RasterConversion Object (GeoMedia Grid)"){#h382938
.jumptemplate target="_self"} object.

*inputRecordset*

The GRecordset that defines a GeoMedia record set to be converted into
an in-memory MFMap object.

*indexFieldName*

A [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} that defines a field in the
inputRecordset that is used to encode values for each record rasterized.
 This index should usually be set to the primary key of the
inputRecordset.  If the indexFieldName is left blank, an incremental
identifier will be used to identify each record that is rasterized.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

*studyArea*

The
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (GeoMedia Grid)"){#h382951
.jumptemplate target="_self"} object that defines which Study Area is
used to determine the rasterization clipping extents (i.e. only features
that fall spatially within the extents of the specified Study Area are
rasterized).

*pointCollisionHandlingType*

An
[MFCollisionFunction](mfcollisionfunction_enumeration.htm "MFCollisionFunction Enumeration (GeoMedia Grid)"){#h382971
.jumptemplate target="_self"} value that sets the point collision
handling type. Note: If the record set (inputRecordset) contains only
features that are not point-based, this argument is ignored.

*progressIndicator*

The
[IMFProgressIndicator](imfprogressindicator.htm "IMFProgressIndicator Object (Keigan Grid)"){#h382972
.jumptemplate target="_self"} object that handles progress messages.
This argument is optional.

## Return Type {#p34450048 .heading2 fragmentid="267772"}

*DataType*

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}

*Description*

Contains the rasterized features.

## Remarks {#p34450053 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
