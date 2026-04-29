##### SaveToStudyArea Method (Layer - Grid Analysis) {#t380614 .heading5}

SaveToStudyArea method defines which raster layer is to be saved to the
targetStudyArea.

## Syntax {#p34449019 .heading2 fragmentid="5002"}

`object.SaveToStudyArea(rasterLayer, targetStudyArea, rasterLayerName)`{.monospace}

## Elements {#p34449021 .heading2 fragmentid="321635"}

`o`{.monospace}*bject*

Required. The
[Layer](LayerObject.htm "Layer Object (Grid Analysis)"){#h386503
.jumptemplate target="_self"} object.

*rasterLayer*

The [MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954
.jumptemplate target="_self"} object that defines which raster layer is
to be registered with MFSupport.

*targetStudyArea*

The
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951
.jumptemplate target="_self"} object that defines which Study Area will
contain the resulting MFFeature.

*rasterLayerName*

A [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} that defines the name of the mfm
file that will be saved on disk and the resulting raster layer name
(i.e. the name that is shown in Grid Analysis as the layer name in the
Study Area list under the target Study Area)..

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

## Return Type {#p34449030 .heading2 fragmentid="267772"}

*DataType*

[MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (Grid Analysis)"){#h382956
.jumptemplate target="_self"}

*Description*

Contains an MFMap object.

## Remarks {#p34449035 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
