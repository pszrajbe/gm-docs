##### VectorizeRasterLayer Method (RasterConversion - Grid Analysis) {#t380621 .heading5}

### First Implementation {#p34450111 .heading3 fragmentid="1342662"}

The is the first of the two implementations of the VectorizeRasterLayer
method.  This implementation allows the user to vectorize a raster layer
(MFMap) object to an existing GeoMedia GRecordset (targetRecorset).
 This version of VectorizeRasterLayer creates records in an existing
record set.

## Syntax {#p34450113 .heading2 fragmentid="5002"}

`object.VectorizeRasterLayer(studyArea, rasterLayer, targetRecordset, targetValueField, vectorOutputType, useValueAsKey, progressIndicator)`{.monospace}

## Elements {#p34450115 .heading2 fragmentid="321635"}

*object*

Required. The
[RasterConversion](rasterconversion_object.htm "RasterConversion Object (Grid Analysis)"){#h382938
.jumptemplate target="_self"} object.

*studyArea*

The
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951
.jumptemplate target="_self"} object that specifies the Study Area that
contains the raster layer (rasterLayer) to be converted to vector.

*rasterLayer*

The [MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954
.jumptemplate target="_self"} object that defines which raster layer
(rasterLayer) is to be converted.

*targetRecordset*

The GRecordset that specifies which GeoMedia record set the results will
be written to.  The targetRecordset must already exist.  Note:  This
targetRecordset can be a Custom Data Pipe (CDP).

*targetValueField*

A [![](arrowright.gif){#i382974 .expandicon
border="0"}String](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"} that defines a name for the new
field.  This new column is created in the targetRecordset.
 Specifically, a new GField based on the specified name is created and
then in turn populated with data values of each grid cell or group of
cells that make up a resulting feature. For example, if a clump of
adjacent cells contain a cell value of 5 and these are converted into a
polygon, the value 5 is inserted into the newly created attribute field.
This is a required argument.

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

*vectorOutputType*

The
[MFVectorOutputType](mfvectoroutputtype.htm "MFVectorOutputType Enumeration (Keigan Grid)"){#h382975
.jumptemplate target="_self"} value that specifies which one of the
vector output algorithms (defined in MFVectorOutputType) to use for the
conversion process. Note: If the targetRecordset is point-based or
linear-based, this argument is ignored.

*useValueAsKey*

A [![](arrowright.gif){#i382974_2 .expandicon
border="0"}Bool](javascript:toggleBlock('382974_2') "Boolean"){#h382974_2
.expandingblocktemplate target="_self"} that toggles the use value as
key on and off. Note: When the raster layer (rasterLayer) is of
fixed-point data, this value can be set to True or False. For more
information on the differences between the two options, see Grid \>
Layer \> Vectorize to Feature Class in the Grid Analysis Help. However,
if the raster layer (rasterLayer) is of floating-point data, this value
can only be set to False.  When useValueAsKey is True, the value of the
cell will be used as the primary key value for the feature.  If True,
and the values are not unique, an error will result.  *useValueAsKey* is
used only for Point features.

::: {#d382974_2 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

*progressIndicator*

The
[IMFProgressIndicator](imfprogressindicator.htm "IMFProgressIndicator Object (Keigan Grid)"){#h382972
.jumptemplate target="_self"} object that handles progress messages.
This argument is optional.

## Return Type {#p34450132 .heading2 fragmentid="267772"}

There is no return type for this method.

## Remarks {#p34450134 .heading2 fragmentid="146480"}

### Second Implementation {#p34450136 .heading3 fragmentid="1342675"}

This is the second of the two implementations of the
VectorizeRasterLayer method.  This implementation allows the user to
vectorize a raster layer (MFMap) object to a new GeoMedia FeatureClass.
 This version of VectorizeRasterLayer creates a new feature class and
outputs features to the newly created class.

## Syntax {#p34450138 .heading2 fragmentid="5002"}

**object.VectorizeRasterLayer(studyArea, rasterLayer,
outputFeatureClassName, conversionType, vectorOutputType, useValueAsKey,
progressIndicator)**

## Elements {#p34450140 .heading2 fragmentid="321635"}

*object*

Required. The
[RasterConversion](rasterconversion_object.htm "RasterConversion Object (Grid Analysis)"){#h382938_2
.jumptemplate target="_self"} object.

*studyArea*

The
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951_2
.jumptemplate target="_self"} object that specifies the Study Area that
contains the raster layer (rasterLayer) to be converted to vector.

*rasterLayer*

The [MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954_2
.jumptemplate target="_self"} object that defines which raster layer
(rasterLayer) is to be converted.

*outputFeatureClassName*

A [![](arrowright.gif){#i382974_3 .expandicon
border="0"}String](javascript:toggleBlock('382974_3') "Boolean"){#h382974_3
.expandingblocktemplate target="_self"} that specifies the name of the
feature class that will be created. The new feature is placed in the
same connection as the Study Area. Note: This string is evaluated for
use as a GDO table name. If this string contains invalid characters, an
exception is generated.

::: {#d382974_3 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

*conversionType*

The
[MFRasterToVectorType](mfrastertovectortype.htm "MFRasterToVectorType Enumeration (Keigan Grid)"){#h382976
.jumptemplate target="_self"} value that specifies which one of the
three vector output types is desired. For more information on the
differences between the three options, see Grid \> Layer \> Vectorize to
Feature Class in the Grid Analysis Help.

*vectorOutputType*

The
[MFVectorOutputType](mfvectoroutputtype.htm "MFVectorOutputType Enumeration (Keigan Grid)"){#h382975_2
.jumptemplate target="_self"} value that specifies which of the vector
output algorithms to use for the conversion process. Note: If the
conversionType is point-based or linear-based, this argument is ignored.

*useValueAsKey*

A [![](arrowright.gif){#i382974_4 .expandicon
border="0"}Bool](javascript:toggleBlock('382974_4') "Boolean"){#h382974_4
.expandingblocktemplate target="_self"} that toggles the use value as
key on and off. Note: When the raster layer (rasterLayer) is of
fixed-point data, this value can be set to True or False. For more
information on the differences between the two options, see Grid \>
Layer \> Vectorize to Feature Class in the Grid Analysis Help. However,
if the raster layer (rasterLayer) is of floating-point data, this value
can only be set to False.  When useValueAsKey is True, the value of the
cell will be used as the primary key value for the feature.  If True,
and the values are not unique, an error will result.  *useValueAsKey* is
used only for Point features.

::: {#d382974_4 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

*progressIndicator*

The
[IMFProgressIndicator](imfprogressindicator.htm "IMFProgressIndicator Object (Keigan Grid)"){#h382972_2
.jumptemplate target="_self"} object that handles progress messages.
This argument is optional.

## Return Type {#p34450157 .heading2 fragmentid="267772"}

There is no return type for this method.

## Remarks {#p34450159 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
