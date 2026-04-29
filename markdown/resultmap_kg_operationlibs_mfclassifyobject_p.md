##### ResultMap Property (MFClassify) {#t381960 .heading5}

# ResultMap Property (MFClassify - Keigan Grid) {#p35266924 .heading1 fragmentid="1347967"}

The ResultMap property defines the output map. Cell values reflect the
classification categories defined by the training map specified by the
[TrainingMap](trainingmap.htm "TrainingMap Property (MFClassify - Keigan Grid)"){#h385052
.jumptemplate target="_self"} property. The value of each cell indicates
the class most likely to be present there. A cell with data value
\"[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"}\" in any of the input maps will
result in the corresponding cell in the output map having value
\"Void.\"

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

## Syntax {#p35266926 .heading2 fragmentid="5002"}

`object.ResultMap`{.monospace}

## Elements {#p35266928 .heading2 fragmentid="321635"}

*object*

Required. The
[MFClassify](mfclassify.htm "MFClassify Object (Keigan Grid)"){#h384941
.jumptemplate target="_self"} object.

## DataType {#p35266931 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} (read-only).

## Remarks {#p35266933 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
