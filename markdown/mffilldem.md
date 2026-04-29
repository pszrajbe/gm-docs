### MFFillDEM Object (Keigan Grid) {#t382033 .heading3}

The FillDEM operation is applied to layers of continuous data values. It
is intended to optimize DEMs for hydrologic analysis. It produces a
layer representing a smoothed surface, with depressions (which could
interfere with the modeling of surface run-off) filled in.

The operation begins with an identification and \"filling\" of
single-cell pits. The value of each cell is compared with the values of
the eight adjacent cells. Cells with a value that is less than any of
the eight adjacent cells are considered to be single-cell pits, and are
reassigned a value equal to that of the lowest value of the eight
adjacent cells.

The next step is a flow direction analysis. For each cell, the relative
elevations of the eight adjacent cells are considered. Each of the
adjacent cells is characterized as either contributing flow into the
focus cell, receiving flow from the focus cell, or neither contributing
nor receiving flow. A cell is considered \"anomalous\" (in flow terms)
if it meets at least one of three conditions: (1) the cell contributes
flow out to more than one adjacent cell; (2) the cell does not
contribute flow out to any other cell; or, (3) the cell both contributes
and receives flow from the same adjacent cell.

The drainage basin for each anomalous cell is then identified, where
\"drainage basin\" is defined as all cells that contribute flow into
that cell. The elevation of each cell on the periphery of the drainage
basin is compared with the elevation values of the adjacent cells
outside basin, and the basin outlet \-- the point at which the flow
would exit the basin \-- is identified.

The value of each cell in the basin is then compared with the elevation
value of the basin outlet. All cells with value
[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"}, or with values less than that
of the outlet are assigned the value of the outlet; all other cells
retain their original values. This produces a layer of interim values.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

The flow analysis is repeated on the layer of interim values. If no
anomalous cells are found, the interim layer is accepted as the output
layer. If anomalous cells are found, the process is continued and
repeated until no anomalies are found.

## Properties {#p35301358 .heading2 fragmentid="900"}

- [[ProgressIndicator](progressindicator_kg_operationlibs_mffilldemobject_p.htm "ProgressIndicator Property (MFFillDEM - Keigan Grid)"){#h385155
  .jumptemplate target="_self"}]{#p35301359}
- [[ResultMap](resultmap_kg_operationlibs_mffilldemobject_p.htm "ResultMap Property (MFFillDEM - Keigan Grid)"){#h385156
  .jumptemplate target="_self"}]{#p35301360}
- [[SourceMap](sourcemap_kg_operationlibs_mffilldemobject_p.htm "SourceMap Property (MFFillDEM - Keigan Grid)"){#h385157
  .jumptemplate target="_self"}]{#p35301361}

<!-- -->

- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35301363}
- [Define the output map.]{#p35301364}
- [Specify a map of continuous data values, typically a DEM (digital
  elevation model).]{#p35301365}

## Methods {#p35301366 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mffilldemobject_m.htm "Execute Method (MFFillDEM - Keigan Grid)"){#h385158
  .jumptemplate target="_self"}]{#p35301367}

The Execute method results in a new map created according to the
properties of the MFFillDEM object.

## Remarks {#p35301369 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
