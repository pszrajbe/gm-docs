##### TransformWorldCoordinate Method (RasterQuery - Grid Analysis) {#t380633 .heading5}

#### First Implementation {#p34451693 .heading4 fragmentid="1342662"}

The TransformWorldCoordinate method .

## Syntax {#p34451695 .heading2 fragmentid="5002"}

`object.TransformWorldCoordinate(studyArea, rasterLayer, worldX, worldY)`{.monospace}

## Elements {#p34451697 .heading2 fragmentid="321635"}

*object*

Required. The
[RasterQuery](rasterquery_object.htm "RasterQuery Object (Grid Analysis)"){#h382941
.jumptemplate target="_self"} object.

*studyArea*

The
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951
.jumptemplate target="_self"} object that specifies the Study Area that
contains the raster layer (rasterLayer) to be queried.

*rasterLayer*

The [MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954
.jumptemplate target="_self"} object that defines which raster layer
(rasterLayer) in the Study Area is to be queried.

*worldX*

A [![](arrowright.gif){#i382960 .expandicon
border="0"}Double](javascript:toggleBlock('382960') "Double"){#h382960
.expandingblocktemplate target="_self"} that defines the X value for the
world coordinate. This coordinate value must be in the GeoWorkspace
coordinate system.

::: {#d382960 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

*worldY*

A [![](arrowright.gif){#i382960_2 .expandicon
border="0"}Double](javascript:toggleBlock('382960_2') "Double"){#h382960_2
.expandingblocktemplate target="_self"} that defines the Y value for the
world coordinate. This coordinate value must be in the GeoWorkspace
coordinate system.

::: {#d382960_2 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

## Return Type {#p34451708 .heading2 fragmentid="267772"}

[RasterLayerCellInformation](rasterlayercellinformation_object.htm "RasterLayerCellInformation Object (Grid Analysis)"){#h382942
.jumptemplate target="_self"}

## Remarks {#p34451710 .heading2 fragmentid="146480"}

\-\-\--

#### Second Implementation {#p34451712 .heading4 fragmentid="1342675"}

This is the second of the two implementations of the
TransformWorldCoordinate method.  This implementation of the method uses
the output from ReadGridInformationFromLegendEntry to return a Grid
Raster Layer Cell Information object based upon the information in the
RasterLayerSourceInformation object returned by
ReadGridInformationFromLegendEntry at a given X,Y coordinate.

## Syntax {#p34451714 .heading2 fragmentid="5002"}

`object.TransformWorldCoordinate(rasterLayerSourceInformation, gridSupportObject, worldX, worldY)`{.monospace}

## Elements {#p34451716 .heading2 fragmentid="321635"}

*object*

Required. The
[RasterQuery](rasterquery_object.htm "RasterQuery Object (Grid Analysis)"){#h382941_2
.jumptemplate target="_self"} object.

*rasterLayerSourceInformation*

Used to determine which raster layer is to be queried. Also, used in
conjunction with the gridSupportObject (see below) to determine the
Study Area containing the raster layer.

*gridSupportObject*

Used to determine which raster layer and Study Area are to be queried.
Note: This argument is used in tandem with the
[rasterLayerSourceInformation](rasterlayersourceinformation_object.htm "RasterLayerSourceInformation Object (Grid Analysis)"){#h382943
.jumptemplate target="_self"} argument.

*worldX*

A [![](arrowright.gif){#i382960_3 .expandicon
border="0"}Double](javascript:toggleBlock('382960_3') "Double"){#h382960_3
.expandingblocktemplate target="_self"} that defines the X value for the
world coordinate. This coordinate value must be in the GeoWorkspace
coordinate system.

::: {#d382960_3 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

*worldY*

A [![](arrowright.gif){#i382960_4 .expandicon
border="0"}Double](javascript:toggleBlock('382960_4') "Double"){#h382960_4
.expandingblocktemplate target="_self"} that defines the Y value for the
world coordinate. This coordinate value must be in the GeoWorkspace
coordinate system.

::: {#d382960_4 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

## Return Type {#p34451727 .heading2 fragmentid="267772"}

[RasterLayerCellInformation](rasterlayercellinformation_object.htm "RasterLayerCellInformation Object (Grid Analysis)"){#h382942_2
.jumptemplate target="_self"}

## Remarks {#p34451729 .heading2 fragmentid="146480"}

\-\-\--

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
