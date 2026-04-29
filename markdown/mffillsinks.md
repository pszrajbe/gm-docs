### MFFillSinks Object (Keigan Grid) {#t382041 .heading3}

The FillSinks operation is applied to layers of continuous data values.
It is designed to optimize DEMs for hydrologic analysis. In effect, it
\"fills\" all single-cell depressions.

The value of each cell of the input layer is compared with the values of
the eight adjacent cells. When the eight adjacent cells all have
non-[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} values, and when the value of
the cell being considered is less than the value of any of the
surrounding cells, it is assigned the smallest value of the eight
adjacent cells. Otherwise, the value remains the same.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

Cells in the input layer with value Void result in cells with the value
Void in the output layer. The values of cells on the edges of the input
layer, regardless of the values of the surrounding cells, are carried
over to the output layer.

## Properties {#p35301976 .heading2 fragmentid="900"}

- [[ProgressIndicator](progressindicator_kg_operationlibs_mffillsinksobject_p.htm "ProgressIndicator Property (MFFillSinks - Keigan Grid)"){#h385164
  .jumptemplate target="_self"}]{#p35301977}
- [[ResultMap](resultmap_kg_operationlibs_mffillsinksobject_p.htm "ResultMap Property (MFFillSinks - Keigan Grid)"){#h385165
  .jumptemplate target="_self"}]{#p35301978}
- [[SourceMap](sourcemap_kg_operationlibs_mffillsinksobject_p.htm "SourceMap Property (MFFillSinks - Keigan Grid)"){#h385166
  .jumptemplate target="_self"}]{#p35301979}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35301980}
- [Define the output map.]{#p35301981}
- [Specify a map of continuous data values, typically a DEM (digital
  elevation model).]{#p35301982}

## Methods {#p35301983 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mffillsinksobject_m.htm "Execute Method (MFFillSinks - Keigan Grid)"){#h385167
  .jumptemplate target="_self"}]{#p35301984}

The Execute method results in a new map created according to the
properties of the MFFillDEM object.

## Remarks {#p35301986 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
