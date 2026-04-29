##### TrainingMap Property (MFClassify - Keigan Grid) {#t381962 .heading5}

The TrainingMap property specifies the
[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} object that defines typical locations and spectral or
variable values of the classes being identified. The training map must
have the same coverage, cell resolution, and orientation as all of the
input maps identified with the
[SourceMap](sourcemaps_kg_operationlibs_mfclassifyobject_p.htm "SourceMaps Property (MFClassify - Keigan Grid)"){#h385051
.jumptemplate target="_self"} property.

The training map consists of polygons with values that uniquely identify
the classes to be identified (for example, types of vegetation). The
polygons should not contain any cells not of the specific class, or any
cells located at class boundaries. The polygons should also have
locations that are representative of the locations of the classes. When
possible, it is best to have a number of polygons of a few cells each,
widely dispersed over the study area, for each class. The values of the
training polygons must be different than the values of the input maps.

A cell with data value [![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} in any of the input maps will
result in the corresponding cell in the output map having value Void.
The classification polygons of the training map should not correspond to
Void cells in any of the input maps.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

## Syntax {#p35520940 .heading2 fragmentid="5002"}

`object.TrainingMap`{.monospace}

## Elements {#p35520942 .heading2 fragmentid="321635"}

*object*

Required. The
[MFClassify](mfclassify.htm "MFClassify Object (Keigan Grid)"){#h384941
.jumptemplate target="_self"} object.

## DataType {#p35520945 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954_2 .jumptemplate
target="_self"}.

## Remarks {#p35520947 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
