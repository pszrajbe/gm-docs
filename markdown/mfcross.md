#### MFCross Object (Keigan Grid) {#t382004 .heading4}

The MFCross object creates a new map by assigning data values to each
cell based on the unique combinations of data values (or ranges of data
values) for the corresponding cell in at least two, and up to 20, input
maps. Input map value combinations that are not explicitly assigned an
output value result in output map cells with the value
\"[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} \". Legend text is created for
the new map, with each legend entry listing the unique combination of
input values that produced that value in the output map.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

![](385113.gif){#f385113 .embeddedgiffiletemplate height="158"
width="200" vspace="0" hspace="0" align="bottom" border="0"}

To execute the Cross operation the
[SourceMaps](sourcemaps_kg_operationlibs_mfcrosslibrary_mfcrossobject_p.htm "SourceMaps Property (MFCross - Keigan Grid)"){#h385115
.jumptemplate target="_self"} property must be defined. The input maps
must have the same origin, orientation, and cell resolution, and their
coverage should include a minimum of one cell in common.

## Properties {#p35298888 .heading2 fragmentid="900"}

- [[Assignments](assignments.htm "Assignments Property (MFCross - Keigan Grid)"){#h385116
  .jumptemplate target="_self"}]{#p35298889}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfcrosslibrary_mfcrossobject_p.htm "ProgressIndicator Property (MFCross - Keigan Grid)"){#h385117
  .jumptemplate target="_self"}]{#p35298890}
- [[ResultMap](resultmap_kg_operationlibs_mfcrosslibrary_mfcrossobject_p.htm "ResultMap Property (MFCross - Keigan Grid)"){#h385118
  .jumptemplate target="_self"}]{#p35298891}
- [[SourceMaps](sourcemaps_kg_operationlibs_mfcrosslibrary_mfcrossobject_p.htm "SourceMaps Property (MFCross - Keigan Grid)"){#h385115_2
  .jumptemplate target="_self"}]{#p35298892}

The properties of the MFCross object provide the following information
and controls:

- [Specify the cell values for the result map and the unique combination
  of input map values to which it will be assigned.]{#p35298894}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35298895}
- [Define the output map.]{#p35298896}
- [Specify the input maps. A minimum of two input maps, and up to 20
  input maps, can be specified.]{#p35298897}

## Methods {#p35298898 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfcrosslibrary_mfcrossobject_m.htm "Execute Method (MFCross - Keigan Grid)"){#h385119
  .jumptemplate target="_self"}]{#p35298899}

The Execute methods results in a new map being created according to the
properties of the MFCross object.

## Remarks {#p35298901 .heading2 fragmentid="146480"}

The Cross operation is useful for performing Boolean searches on map
data. For example, the Cross operation could be used with input layers
of soil type, soil moisture, surface slope, and surface orientation to
assign cell values that indicate the suitability of each cell for a
specified type of crop.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
